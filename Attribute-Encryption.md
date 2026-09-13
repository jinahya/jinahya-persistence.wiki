# Attribute Encryption

**Artifact:** `io.github.jinahya:jinahya-persistence-crypto`
**Package:** `com.github.jinahya.persistence.crypto`
**Depends on:** `jinahya-persistence-utils` (`compile`) — the only `compile` dependency in the whole reactor
**Also (all `provided`):** `jakarta.annotation-api`, `jakarta.enterprise.cdi-api`, `jakarta.inject-api`,
`jakarta.persistence-api`, `jakarta.validation-api`, `org.jspecify:jspecify`

Application-level encryption of selected entity attributes, driven by entity lifecycle callbacks.

> **Read [Structural limits](#structural-limits) before adopting this.** The approach has consequences that no amount of
> configuration removes — most notably that *reading* an entity leaves it dirty and provokes an `UPDATE`.

## The shape

An entity carries the value **twice**: the annotated attribute holds the plaintext and is nulled before the row is
written, and a second, `byte[]`-typed attribute of the same entity holds the ciphertext.

```java
@__EncryptedEntity
@Entity
@EntityListeners(MyEncryptionListener.class)
class MyEntity {

    // the plaintext; nulled by encrypt(), restored by decrypt().
    // insertable = false is required — see below
    @__EncryptedAttribute                     // defaults to the attribute below, by name
    @Nullable
    @Basic(optional = true)
    @Column(name = "social_security_number", nullable = true, insertable = false)
    private String socialSecurityNumber;

    // the ciphertext; the ATTRIBUTE name, not the column name, is what the annotation refers to
    @Nullable
    @Basic(optional = true)
    @Column(name = "social_security_number_enc", nullable = true)
    private byte[] socialSecurityNumberEnc__;
}
```

`@__EncryptedAttribute` pairs the two **by attribute name**. An empty `encryptedAttribute()`, the default, means the
annotated attribute's name suffixed with `Enc__`. Name the counterpart explicitly to use anything else.

## The three pieces

| Type | Half | Who implements it |
| --- | --- | --- |
| `__EncryptionManager` | cryptographic — derives the encryption identifier, encrypts, decrypts | **your application** |
| `__EncryptionService` | mapping — walks the metamodel, converts values to bytes, moves them between the two attributes | abstract; subclass and inject |
| `__EncryptionListener` | lifecycle — ties the service to the entity callbacks | abstract; subclass and register |

```java
public interface __EncryptionManager {

    @NotBlank String getEncryptionIdentifier(@Valid @NotNull Object entityInstance);

    @NotNull byte[] encrypt(@NotBlank String encryptionIdentifier, @NotNull byte[] decryptedBytes);

    @NotNull byte[] decrypt(@NotBlank String encryptionIdentifier, @NotNull byte[] encryptedBytes);
}
```

`__EncryptionService` is constructed with an `EntityManagerFactory` and an `__EncryptionManager`, and exposes
`encrypt(Object)` and `decrypt(Object)`. It caches managed types, their attributes, and validated mappings in
`ConcurrentHashMap`s belonging to the instance — a JVM-wide cache would hand one persistence unit's metadata to
another which happens to manage a class of the same name.

`__EncryptionServiceQualifier` is a CDI `@Qualifier` for a service implementation, applicable to `TYPE`, `FIELD`,
`METHOD` and `PARAMETER` so it can be declared on the bean *and* named at the injection point.

## Wiring

`__EncryptionListener`'s callbacks only log. A subclass supplies an `__EncryptionService` through
`getEncryptionService()` and calls `encrypt(Object)` / `decrypt(Object)` from the callbacks it needs.

**Encrypt from `@PrePersist` and `@PreUpdate`, never from `@PostPersist` or `@PostUpdate`** — the row is already
written by the time the post-callbacks run, so encrypting there stores the plaintext. Decrypt from `@PostLoad`.

Instances of a class not annotated `@__EncryptedEntity` are silently skipped by both `encrypt` and `decrypt`.
`@__EncryptedEntity` is `@Inherited`, so a subclass of an annotated entity is covered.

The listener never hands an entity instance to the logger — an entity's `toString()` routinely prints its
attributes, and a decrypted instance would put the plaintext straight into the log. It logs a class name and an
identity hash instead.

## Constraints

Every annotated attribute of a managed type is validated once, in full, **before any instance is touched**, so an
inconsistent mapping cannot leave an instance half-encrypted. The walk descends through the whole reachable
embeddable graph, cycle-guarded, to completion first.

A mapping which breaks any of these is rejected with a `RuntimeException` naming the attributes and the reason:

**The plaintext (decrypted) attribute**

* must be `BASIC` — an annotated `@Embedded`, `@ElementCollection` or association is an error, not something skipped
* must not be of a primitive type (encrypting nulls it)
* must not be an identifier or a version attribute
* must be optional
* its column must be **non-insertable** — otherwise an `INSERT` can carry the plaintext
* its column must be nullable — encrypting nulls it

**The ciphertext (encrypted) attribute**

* must exist under the resolved name
* must not be the annotated attribute itself
* must be `BASIC`, and typed `byte[]`
* must not be an identifier or a version attribute
* must be optional
* must not itself be annotated `@__EncryptedAttribute`
* must be paired only once
* its column must be insertable **and** updatable — otherwise the ciphertext cannot be stored
* its column must be nullable — decrypting nulls it

An `@Embedded` attribute may not itself be annotated; annotate the attributes inside the embeddable, which is
descended into.

### How the column rules are established

Jakarta Persistence exposes no portable accessor for effective per-column metadata: neither the metamodel,
`PersistenceUnitUtil`, `SchemaManager` nor `EntityManagerFactory.getProperties()` reports whether a column is
insertable. So the module resolves what it can from annotations, and lets an application supply the rest through an
overridable hook:

```java
protected ColumnRules resolveColumnRules(ManagedType<?> rootType,
                                         List<Attribute<?, ?>> embeddingPath,
                                         Attribute<?, ?> attribute);
```

`ColumnRules` is a record of `insertable`, `updatable`, `nullable` — each `YES`, `NO` or `UNKNOWN` — plus a `source`
string used only for diagnostics.

The default implementation describes the **annotation** mapping. It resolves the applicable `@AttributeOverride` —
searching the root class, and anything it inherits a mapping from, by the whole dotted path, then each embedding
attribute by its own suffix, outermost winning — and otherwise reads the attribute's own `@Column`, honouring the
annotation defaults when neither is present.

Note that an override carries its own `@Column`, with its own defaults, so **an override which only renames a column
restores `insertable = true`** even when the embeddable's own member declares otherwise. The same embeddable can
therefore be safe on one embedding path and unsafe on another, which is why mappings are validated and cached **per
path, not per type**.

`UNKNOWN` is rejected, never assumed safe: a fact that cannot be established is treated exactly like a fact known to
be wrong. What the default cannot see is an `orm.xml` mapping that makes an annotation-safe attribute unsafe — **if
you map in `orm.xml`, override this method** for the paths your configuration covers, state the facts it establishes,
and delegate the rest to `super`.

An implementation of this hook is *trusted*: returning `NO` for a column which is in fact insertable authorizes a
mapping which writes the plaintext. It is called under a cache, so it has to be thread-safe and has to return the
same facts for the lifetime of the service.

## Structural limits

These are properties of doing application-level encryption through JPA callbacks, not defects.

### Declare the plaintext column `insertable = false` (enforced)

`@PrePersist` fires when `persist()` is called, **not** when the `INSERT` is built, and Jakarta Persistence has no
callback in between. Anything assigned to an encrypted attribute after `persist()` is therefore unencrypted when the
statement is built:

| after `persist()`, the application sets the plaintext again | Hibernate 7.4 | EclipseLink 5.0 |
| --- | --- | --- |
| plain `@Column` | not written (an `UPDATE` re-encrypts it) | **written, and left, in the clear** |
| `@Column(insertable = false)` | not written | not written |

Declaring the column `insertable = false` closes it on every provider, and the mapping is now rejected without it.
That guarantees **INSERT confidentiality only**. On EclipseLink the late assignment is then *dropped* rather than
stored — only one `INSERT` is issued, so no `@PreUpdate` runs to re-encrypt it, and the row keeps the ciphertext of
the earlier value. **Do not modify an encrypted attribute between `persist()` and the flush.**

### Reading an entity writes it

`@PostLoad` runs after the provider has taken its loaded-state snapshot, so moving the value between the two *mapped*
attributes leaves the instance dirty from the moment it is read. Measured on both providers: a transaction which only
reads still issues an `UPDATE`, increments `@Version`, and — encryption being randomized — rewrites the ciphertext
with a fresh IV.

Consequences: **optimistic locking is unusable**, every read shows up in replication, CDC and audit, and a read-only
connection fails. There is no fix inside the standard callbacks; the providers' own pre-statement hooks
(`org.hibernate.event.spi.PreLoadEventListener`, EclipseLink `DescriptorEventListener.postBuild`) operate on the row
before the snapshot and do not have this problem.

### The instance is emptied by the flush

Encrypting nulls the plaintext attribute, so after any flush the application's own object reads back `null` for every
encrypted attribute. Decrypting again from `@PostPersist`/`@PostUpdate` restores it, at the cost of dirtying the
instance once more.

## Not supported

* **Bulk JPQL `UPDATE`/`DELETE`** bypass entity callbacks entirely and leave managed state unsynchronized. Do not
  assign an encrypted attribute in bulk DML; predicates and orderings against a plaintext column match what is
  *stored*, which is `NULL`.
* **Scalar projections** do not load entities, so nothing decrypts them.
* **Collections and associations.** Only `BASIC` and `EMBEDDED` are walked. An encrypted embeddable inside an
  `@ElementCollection` is **not covered and not reported** — the annotation is never even read, and the plaintext is
  persisted to the collection table. This is the module's sharpest edge; see [[Known Limitations]].
  Cascaded entities need their own listener registration.
* **The shared (second-level) cache.** The test persistence units set `shared-cache-mode` to `NONE`; nothing here is
  proven against a cache hit.
* **Setting an already-encrypted attribute to `null`.** With the plaintext `null` and the ciphertext present,
  `encrypt()` reads that as "already encrypted" and leaves it alone, so an erasure cannot be expressed that way.
  Clear the ciphertext attribute as well.

## Encoding

The `__EncryptionManager` receives, and returns, an array of bytes. Values are turned into those bytes by java type,
big-endian, and are self-contained — a value is reconstructed from its bytes without consulting the database. The
sizes are of the plaintext encoding, before the manager is called.

| attribute | bytes | encoding |
| --- | --- | --- |
| `Boolean` | `1` | `0` for `false`, `1` for `true` |
| `Byte` | `1` | the value |
| `Short` | `2` | big endian |
| `Character` | `2` | big endian |
| `Integer` | `4` | big endian |
| `Float` | `4` | the raw 32-bit int |
| `Long` | `8` | big endian |
| `Double` | `8` | the raw 64-bit long |
| `UUID` | `16` | most significant bits + least significant bits |
| `String` | variable | UTF-8 |
| `BigInteger` | variable | `toByteArray()` |
| `BigDecimal` | variable | `scale()` (4) + `unscaledValue()` |
| `LocalDate` | `8` | `toEpochDay()` |
| `LocalTime` | `8` | `toNanoOfDay()` |
| `LocalDateTime` | `16` | date + time |
| `OffsetTime` | `12` | local time (8) + offset seconds (4) |
| `OffsetDateTime` | `20` | local date-time (16) + offset seconds (4) |
| `Instant` | `12` | epoch second (8) + nano (4) |
| `Year` | `4` | `getValue()` |
| `java.util.Date` | `8` | `getTime()` |
| `java.util.Calendar` | `8` | `getTime().getTime()` |
| `java.sql.Date` | `8` | `getTime()` |
| `java.sql.Time` | `8` | `getTime()` |
| `java.sql.Timestamp` | `16` | `toInstant()` (12) + 4 unused |
| `byte[]` | `length` | as is |
| `Byte[]` | `length` | unboxed; prefer `byte[]` |
| `char[]` | `2 × length` | each `char` big endian |
| `Character[]` | `2 × length` | unboxed; prefer `char[]` |
| `enum` | variable | `name()` as a `String` |
| `java.io.Serializable` | variable | java serialization; **not platform-independent** |

Any other type is rejected with a `RuntimeException`.

`java.sql.Date`, `java.sql.Time` and `java.sql.Timestamp` are matched **before** `java.util.Date`, so a `Timestamp`
keeps its nanos rather than being truncated to milliseconds.

The five legacy date/time types are supported but
[deprecated by Jakarta Persistence 3.2](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2#deprecations);
prefer the `java.time` types. Types outside §2.6 that providers accept natively — `ZonedDateTime`, `Duration` — fall
through to the `Serializable` branch and round-trip via the JDK serial form rather than a compact codec: correct, but
opaque and bulkier than the neighbouring encodings.

## Not implemented

| Element | State |
| --- | --- |
| `__SecureAttributeConveter` (`OfBytes`, `OfString`) | the single-attribute, single-column alternative; all conversion methods throw `UnsupportedOperationException`. The class name is misspelled and kept as is for source compatibility. |
| `@__EncryptionIdentifier` | declared, never read |
| `__EncryptedEntity.encryptionIdentifierAttribute()` | declared, never read |

The identifier comes only from `__EncryptionManager.getEncryptionIdentifier(Object)`.

### The identifier stays a `String`

A typed `__EncryptionManager<T>` was weighed and rejected. CDI resolution is the visible cost — a raw injection point
does not satisfy a `__EncryptionManager<KeyRef>` bean (CDI 4.1 §2.4.2.1), so every downstream raw `@Inject` would fail
at deploy time. The deciding cost is that the identifier's natural end state is a *column* — that is what honoring
`encryptionIdentifierAttribute()` means — and a `String` is what a column holds.

So structure belongs inside implementations, rendered to `String` at the boundary. And keep **two layers, not one**:
the identifier answers *whose key*; the ciphertext frame answers *which generation of it*. Rotation must never change
the identifier — only the ciphertext travels with the row, so only the ciphertext can carry a version. The reference
manager in the test sources frames its own ciphertext as `iv || key || aad || ciphertext`.

Because `encrypt()` nulls the plaintext, the identifier can today only key off state that both survives the round
trip and never changes for the life of the row.
