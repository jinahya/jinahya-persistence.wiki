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

* `applyUnwrappedConnection` **does not close** the connection it hands to the function, and accepts (with a
  `WARNING`) a manager not joined to a transaction.
* On the Hibernate fallback route, acquisition and application happen in one step, so a function that throws *there*
  is wrapped in a `RuntimeException` rather than propagated unchanged. On the primary route it propagates unchanged.
* `__EntityManagerUtils.getIdentifier(EntityManager, Object)` is `@Deprecated(forRemoval = true)`.
* Type lookups (`__ManagedTypeUtils`, `__EntityTypeUtils`) are **not cached**, on purpose — a cache keyed by class
  alone would answer from the wrong persistence unit and would pin classes for the life of the JVM.
* `__AttributeUtils` keeps one deliberate cache, of resolved setters, keyed by `(class, attribute)`. Its entries —
  and so the classes they name — live as long as the class holding the map.

## `jinahya-persistence-more` — converters

* `__StringAttributeConverter.OfFloat` / `OfDouble` round-trip through `BigDecimal`, which is **not bit-exact for
  every value**, and **`-0.0` reads back as `0.0`**. `NaN` and the infinities are special-cased and do round-trip.
* `__JoinedStringAttributeConverter` **cannot distinguish an empty list from a list holding one empty element**;
  both write an empty column value, which reads back as the latter.
* An empty delimiter is rejected. An element converting to `null`, to a value containing the delimiter, or to a
  joined form that does not split back identically, is rejected on write rather than silently corrupted.
* None of the abstract bases carries `@Converter`; a concrete subclass has to declare it.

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
