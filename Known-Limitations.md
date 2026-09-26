# Known Limitations

What each module deliberately does not do, and where the sharp edges are. Nothing here is a bug report — the
[issue tracker](https://github.com/jinahya/jinahya-persistence/issues) is the backlog.

## Across the project

* **Jakarta EE 11 only.** EE 10 support was removed and must not be reintroduced as a platform profile; EE 12 has no
  released umbrella BOM and cannot be adopted yet. See [[Build and Profiles]].
* **No `module-info.java`, no `Automatic-Module-Name`.** The artifacts are classpath artifacts; on the module path
  they get filename-derived automatic module names.
* **`jinahya-persistence-test-utils` is not published** to Maven Central.
* **Naming a single Maven profile breaks the build** — it deactivates every `activeByDefault` profile, leaving no
  persistence provider. Always name one profile per axis.

## `jinahya-persistence-utils`

* The connection handed to `applyUnwrappedConnection` / `acceptUnwrappedConnection` is **only borrowed**: it is not
  closed here, and the function must not close it, commit or roll back on it, or keep it beyond its own return.
* A manager not joined to a transaction is accepted, with a `WARNING` — and a provider is free to hand out no
  connection at all outside one. EclipseLink's `null` in that case becomes a `PersistenceException`.
* Both providers wrap whatever the function throws. The wrapper is peeled back off and the function's own throwable
  rethrown, so a caller can catch by type; a failure of the *acquisition* still surfaces as the provider's exception.
* The transaction wrappers drive a **resource-local** transaction only. A container-managed JTA entity manager
  rejects `getTransaction()` with an `IllegalStateException` before any of this can help.
* Type lookups (`__ManagedTypeUtils`, `__EntityTypeUtils`) are **not cached**, on purpose — a cache keyed by class
  alone would answer from the wrong persistence unit and would pin classes for the life of the JVM.
* `__AttributeUtils` keeps one deliberate cache, of resolved setters: a `ClassValue` per runtime class, keyed by
  attribute *name*. Both halves of that key are load-bearing — see [[Persistence Utils]].
* `__EntityManagerUtils.getIdentifier(EntityManager, Object)` — carried `@Deprecated(forRemoval = true)` in the
  working tree, and is now **removed**. Use `__EntityManagerFactoryUtils.getIdentifier(EntityManagerFactory, Object)`
  with the manager's factory.

## `jinahya-persistence-more` — converters

* **The package moved in `0.5.5`** (`…more` → `…more.converter`) and `__StringAttributeConverter` became an
  interface. A converter named in `persistence.xml` or in `@Convert` has to be renamed; see
  [Upgrading to 0.5.5](Attribute-Converters#upgrading-to-055).
* `__NumberStringAttributeConverters.OfFloat` / `OfDouble` round-trip through `BigDecimal`, which is **not bit-exact
  for every value**, and **`-0.0` reads back as `0.0`**. `NaN` and the infinities are special-cased and do
  round-trip.
* **No converter auto-applies.** Every concrete one declares `autoApply = false`, so a `@Convert` or a
  `persistence.xml` entry is required — deliberately, since the `java.time` types the provider already maps would
  otherwise change columns by accident.
* The temporal converters are only as lossless as what reads the column back: a `DateTimeFormatter` given to one
  which drops a field the type carries makes the round trip fail, or quietly return a different value.
* **There is no converter for `TemporalAmount` itself**, and there cannot be: `"P2D"` is a valid `Duration` *and* a
  valid `Period`, and a column alone does not say which type wrote it.
* `Month` and `ZoneOffset` have no converter — neither declares the `parse(CharSequence)` the read defaults to.
* A *lenient* `Y`/`N` converter is a sibling of its strict counterpart, not a subtype: code holding a strict one is
  entitled to the `IllegalArgumentException` it promises.
* `__JoinedStringAttributeConverter` **cannot distinguish an empty list from a list holding one empty element**;
  both write an empty column value, which reads back as the latter.
* An empty delimiter is rejected. An element converting to `null`, to a value containing the delimiter, or to a
  joined form that does not split back identically, is rejected on write rather than silently corrupted.
* None of the abstract bases carries `@Converter`; a concrete subclass has to declare it.
* The `…LongAttributeConverters` families are short on purpose, and the omissions are not oversights:
  `LocalDateTime` is a pair rather than a coordinate and the obvious flattening overflows a `long` outside roughly
  1678–2262; `Instant.toEpochMilli()` is lossy below a millisecond; `OffsetDateTime` and `ZonedDateTime` carry an
  offset or zone no single number holds. `Period` has no numeric form that orders.
* `__TemporalAmountLongAttributeConverters.OfDuration` **throws `ArithmeticException` past ±292 years** —
  `Duration.toNanos()` overflows. Use the string converter where a value can be that large.
* A subclass of `__TemporalAccessorLongAttributeConverter` which supplies a **non-monotonic or lossy** pair of
  functions produces a column which compares wrongly, silently. Nothing checks the contract.

## `jinahya-persistence-more` — self-referencing entities

* The interface describes a **view**, not a mapping: nothing declared on `__SelfReferencing` reaches an implementing
  entity's own accessors, so a property-access entity has to write its own `@Transient`.
* **A marked *field* read on an uninitialized proxy answers `null`** — indistinguishable from a root — because
  reading a field does not trigger the initialization an accessor would. Mark the accessor, or implement
  `getHierarchyParent()` directly, where that matters.
* `parentOf` throws `IllegalStateException` when the class tree carries no `@__SelfReferencingParent` member, or more
  than one. The mark is found by annotation, never by name.
* **Both marks are required** of the types which carry them, as of `0.5.5`. A missing `@__SelfReferencingOrdinal` on
  an `__SelfReferencingOrdered` type is a broken implementation and fails; it no longer means "does not order its
  siblings", which is now said by implementing `__SelfReferencing` alone.
* `@__SelfReferencingOrdinal` may be typed `int` or `Integer`, and **`int` is the trap**: it cannot be unassigned, so
  a forgotten ordinal reads `0` and silently jumps the instance ahead of every sibling placed on purpose. Prefer
  `Integer` with `@NotNull`.
* **The ordinal is not globally comparable.** It orders one sibling group; sorting a flat result by it compiles,
  looks right, and interleaves instances from unrelated parents. Nothing makes two siblings' ordinals distinct
  either — add a unique constraint and order by a tiebreak.
* **The ordinal belongs to the relationship.** Reparenting an instance leaves it meaningless; reparenting and
  reassigning are one operation.
* An override of `getSiblingOrdinal()` must not **throw** for an instance it considers incomplete. Jakarta Validation
  evaluates the constraints by calling it, so a throw aborts the pass — Hibernate Validator reports
  `HV000090: Unable to access getSiblingOrdinal` and nothing else.
* Do not put `@Column` on the marked parent member — Hibernate rejects the mapping.
* The query helpers also throw `IllegalStateException` when a marked member is real but **no persistent attribute
  maps it**, and `IllegalArgumentException` when the class is not an entity of that persistence unit.
* `__SelfReferencingConstants.MIN_DEPTH` and `__SelfReferencingOrdinalConstants.MIN_ORDINAL` are declared and **read
  by nothing**; the constraints are still written `@PositiveOrZero`.

## `jinahya-persistence-more` — attribute enums

* `__AttributeEnum.__OfString.attributeValue()` defaults to `name()`, which re-couples the persisted value to the
  constant name. Override it per constant.
* Validation is **lazy**: an enum with a `null` or duplicated attribute value fails on its first lookup, not at class
  initialization.
* Lookups are type-strict: an `Integer` attribute value does not match a `Long` of the same number.
* Only `Integer` and `Long` get named subtypes; `BigDecimal`, `Double` and `Float` are unsuitable as discriminators
  under `equals`/`hashCode` and are left to callers who know what they are doing.

## `jinahya-persistence-more` — colour

* **No missing components.** CSS Color 4's `none` has no representation; every component is a `double` in a
  `NOT NULL` column.
* **Out-of-range components throw** rather than being clamped (converted values, whose rounding is nobody's fault,
  are clamped).
* **No `equals`/`hashCode`.** Use `hasSameComponentsAs`.
* **Not usable as `@Embeddable`.** Jakarta Persistence does not portably let an `@Embeddable` extend a
  `@MappedSuperclass`.
* An entity extending these **should declare `@Access(AccessType.FIELD)` itself** — EclipseLink rejects it at
  deployment otherwise. And removing the `@Access` annotations from the mapped superclasses silently unmaps every
  component; a test pins that.
* `rgbToHsl` yields hue `0.0` for an achromatic colour, where the spec's sample code yields `NaN`.
* sRGB → CMYK has no normative source; `rgbToCmyk` defines its own contract.

## `jinahya-persistence-more` — temporal intervals

* **`[start, end)` is fixed.** There is no per-row bound type, and no way to write a closed upper bound. Where the
  bound genuinely varies row to row, that is what [[Ordered Ranges]] is for.
* **No overlap and no adjacency**, anywhere. Those are questions about a pair of rows, and a pair of rows is the
  database's to compare.
* **The order of the two points is not validated** — the `@AssertTrue` this class used to carry is gone. A reversed
  interval is inert under containment but *not* under overlap, and widens `MIN`/`MAX` silently. Enforce it with a
  `CHECK` constraint if you want it enforced.
* **No `equals` / `hashCode`.** Both columns are mutable and neither is an identifier.
* An entity extending one of these **should declare `@Access(AccessType.FIELD)` itself** — Hibernate infers it,
  EclipseLink does not, and EclipseLink fails with an NPE on an `@Embeddable` whose mapped-superclass chain has a
  link without one.
* A `@MappedSuperclass` is inherited once, so **one interval per entity**; a second needs the `@Embeddable` form.
* `intervalStart` / `intervalEnd` **cannot be renamed** — only their columns can, via `@AttributeOverride`.
* **No class for `ZonedDateTime`** (the zone does not survive the column) or **`OffsetTime`** (there is no column to
  aim at). Both would fail quietly, which is why neither exists.
* `__MappedLocalTimeInterval`'s axis **does not wrap**: a span across midnight is two rows.
* `__MappedLocalDateTimeInterval` measures elapsed nanoseconds **as though no daylight-saving transition happened**.
* `__MappedYearMonthInterval` must keep its `@Convert` — unconverted, `YearMonth` lands in the column **as bytes**.
* A coarse bound is a claim, not a rounding: widening a date to fit `__MappedYearInterval` **throws the day away**.
* `java.util.Date` and `Calendar` have no interval, and cannot: `@Temporal` is deprecated since 3.2 and cannot reach
  the two attributes in any case.

## `jinahya-persistence-more` — ordered ranges

* **The columns are text, so the database no longer validates the values.** That is the price of carrying the bound
  type as data, and it is the whole reason to prefer [[Temporal Intervals]] where the bound type is uniform.
* **`encode` must be order-preserving and prefix-free, and nothing checks it.** A subclass which breaks either makes
  every predicate answer the wrong rows, silently. Fixed-width ISO forms are free; numbers need a fixed width *and* a
  sign scheme; a variable-width form — `Year.toString()`, `Duration.toString()` — cannot be used at all.
* **The column must be `VARCHAR`, not `CHAR`.** Blank padding moves the marker off the last position; PostgreSQL and
  Oracle then fail loudly, MySQL strips the padding and survives — so the same schema works on one database and not
  another.
* **The collation must be binary or deterministic** (`COLLATE "C"`, a `_bin` collation). Everything here compares by
  UTF-16 code unit, and a case-insensitive or locale-aware collation is a correctness bug for these columns. Even a
  binary collation orders by code point, which inverts against UTF-16 above the surrogate block.
* The **character set** is a separate decision and the one which loses data: MySQL's `utf8` cannot hold a
  supplementary character; `utf8mb4` can.
* **The lower half of a containment cannot be a plain comparison** — `(` sorts before `[`, where a closed lower bound
  starts earlier. It needs the recheck shown on the page.
* `java.time.Period` cannot be a range endpoint: it is not `Comparable`.
* The access-type, one-per-entity and attribute-name limits are the same as for temporal intervals above.

## `jinahya-persistence-crypto`

This module has the most consequential limits. Read [[Attribute Encryption]] in full before adopting it.

### The one silent gap

**An `@__EncryptedAttribute` inside an embeddable reached through `@ElementCollection` is never read.** The traversal
descends into `EMBEDDED` attributes and rejects annotated non-`BASIC` ones, but everything else falls through a bare
`continue`. No validation, no exception, no log line — and the plaintext is persisted to the collection table. This
has been reproduced by execution. It is the worst available failure mode, because the developer wrote the annotation
and therefore believes the value is encrypted.

By contrast, associations are correctly *not* traversed — a `@ManyToOne Child` is an entity with its own callbacks
and encrypts itself. That, too, is silent: a `Child` carrying `@__EncryptedAttribute` but missing
`@__EncryptedEntity`, or whose listener is not registered, is skipped without a word.

### Structural

* **Reading an entity writes it.** `@PostLoad` runs after the loaded-state snapshot, so a read-only transaction still
  issues an `UPDATE`, bumps `@Version`, and rewrites the ciphertext with a fresh IV. **Optimistic locking is
  unusable**; every read reaches replication, CDC and audit; a read-only connection fails.
* **INSERT confidentiality only.** `insertable = false` closes the `persist()`-to-flush window on both providers, but
  on EclipseLink a late assignment is then *dropped* rather than stored.
* **The instance is emptied by the flush** unless the application re-decrypts, which dirties it again.
* **No querying.** Predicates, orderings and scalar projections against a plaintext column see `NULL`; bulk JPQL
  `UPDATE`/`DELETE` bypass callbacks entirely.
* **Erasure cannot be expressed by nulling the plaintext** — with the ciphertext present, `encrypt()` reads that as
  "already encrypted". Clear the ciphertext attribute too.

### Enforcement

* Validation is **lazy**: a mapping is checked the first time an instance of that type is encrypted or decrypted, so
  the guarantees are only as complete as the runtime coverage that reaches each type.
* `resolveColumnRules` sees **annotations only**. An `orm.xml` mapping that makes an annotation-safe attribute unsafe
  is invisible; such an application must override the hook. The hook is *trusted* — returning `NO` for a column that
  is in fact insertable authorizes a mapping which writes the plaintext.
* Mappings are validated and cached **per embedding path**, because an `@AttributeOverride` that only renames a
  column restores `insertable = true`.

### Declared but unimplemented

`__SecureAttributeConveter` (all conversion methods throw), `@__EncryptionIdentifier`, and
`__EncryptedEntity.encryptionIdentifierAttribute()`. The identifier comes only from
`__EncryptionManager.getEncryptionIdentifier(Object)` — and because `encrypt()` nulls the plaintext, it can only key
off state that survives the round trip and never changes for the life of the row.

### Not proven

* Behaviour on a **second-level cache** hit — both test persistence units set `shared-cache-mode` to `NONE`.
* **Deep embeddable nesting** — recursion supports arbitrary depth; no test nests more than one level.
* **Property access** — every crypto test entity uses field access, so `__AttributeUtils.getSetter` and its caching,
  which exist for property-access entities, are exercised by no test in this module.
* **Concurrent first use** of the type/mapping caches.

## `jinahya-persistence-test-utils`

* **`___OfPodam` leaves a field-access entity entirely unpopulated, silently.** PODAM writes through setters only.
* PODAM's constraint support is partial and field-keyed: `@Size`, `@Email`, `@Past` and a `@Min`/`@Max` pair are
  honored; a lone `@Max` is ignored and `@Pattern` yields `null`.
* `___OfEasyRandom` honors **no** Jakarta constraint — Easy Random 6 dropped constraint support — and bypasses
  constructors entirely.
* `___OfInstancio` uses Instancio's existing-object API, still marked **experimental**, and fills only `null` fields
  and primitives still at their default.
* `___OfFixtureMonkey` **requires** a no-argument constructor.
* **No flavor promises a valid instance.** Assert on what matters.
* The location convention reaches **siblings only**: a nested class, a local class or an anonymous class has no
  helper. An `@Embeddable` identifier declared inside its entity must be moved to top level to get one.
