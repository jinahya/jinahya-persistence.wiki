# Getting Started

Every module is independent; pick the one you need. All of them target Jakarta Persistence 3.2 on Java 21 or newer.

## Requirements

| | |
| --- | --- |
| Java (to consume the artifacts) | 21+ |
| Java (to build this repository) | 25 (test sources compile with `--release 25`) |
| Jakarta Persistence | 3.2 |
| Provider | Hibernate ORM 7.2/7.4, or EclipseLink 5.0 — your choice, none is required by the artifacts |

## Adding a module

```xml
<dependency>
  <groupId>io.github.jinahya</groupId>
  <artifactId>jinahya-persistence-utils</artifactId>
  <version><!-- released version --></version>
</dependency>
```

Available artifacts: `jinahya-persistence-utils`, `-more`, `-crypto`, `-more-test`.
`jinahya-persistence-test-utils` is not published to Maven Central.

> **The examples below describe the working tree (`0.5.5-SNAPSHOT`).** The published `0.5.4` artifacts carry an
> older API — `-utils` under `Jinahya…` type names, `-more` without the `converter` package. See
> [Published artifacts](Home#published-artifacts).

Because each module's own dependencies are `provided`, your build supplies the specification APIs it uses:

```xml
<dependency>
  <groupId>jakarta.persistence</groupId>
  <artifactId>jakarta.persistence-api</artifactId>
  <scope>provided</scope>
</dependency>
```

## Run something in a transaction

```java
import static com.github.jinahya.persistence.__EntityManagerUtils.*;

final var count = applyInTransaction(
        entityManager,
        em -> em.createQuery("SELECT COUNT(f) FROM Foo f", Long.class).getSingleResult(),
        false                                   // false: commit; true: roll back
);
```

The `…AndRollback` variants always roll back, which makes them convenient for tests that should leave no trace:

```java
applyInTransactionAndRollback(entityManager, em -> {
    em.persist(new Foo());
    return null;
});
```

See [[Persistence Utils]].

## Store an enum by a value that survives renaming

```java
public enum Status implements __AttributeEnum.__OfInteger<Status> {

    ACTIVE(1),
    SUSPENDED(2);

    Status(final int attributeValue) {
        this.attributeValue = attributeValue;
    }

    @Override
    public Integer attributeValue() {
        return attributeValue;
    }

    private final Integer attributeValue;
}

import com.github.jinahya.persistence.more.converter.__AttributeEnumConverter;

@Converter(autoApply = true)                                 // the annotation is yours to declare
public class StatusConverter extends __AttributeEnumConverter.__OfInteger<Status> {

    public StatusConverter() {
        super(Status.class);
    }
}
```

Renaming `ACTIVE`, or reordering the constants, no longer changes what is in the column. See [[Attribute Enums]].

## Store a list in one column

```java
import com.github.jinahya.persistence.more.converter.__JoinedStringAttributeConverter;

@Converter(autoApply = false)
public class TagsConverter extends __JoinedStringAttributeConverter.__OfStrings {

    public TagsConverter() {
        super(",");                                          // taken literally, not as a regex
    }
}
```

## Store a `java.time` value as text

The ready-made converters are concrete and public, so a column which has to hold ISO-8601 text needs no class of your
own — only `@Convert`, since every one of them is `autoApply = false`:

```java
@Convert(converter = __TemporalAccessorStringAttributeConverters.OfZonedDateTime.class)
@Column(name = "starts_at", nullable = false)
private ZonedDateTime startsAt;          // 2026-09-19T14:33+09:00[Asia/Seoul]
```

Reach for one deliberately: the provider already maps `LocalDate`, `Instant` and friends to real date/time columns.
The cases which earn a converter are a type the provider does not map (`Year`, `YearMonth`, `MonthDay`), a
`ZonedDateTime` whose zone id no `TIMESTAMP` column can hold, or a column shared with a system which reads ISO-8601.

There is the same for `Duration`/`Period` (`__TemporalAmountStringAttributeConverters`), for numbers stored as exact
decimal text (`__NumberStringAttributeConverters`), and for a legacy `'Y'`/`'N'` flag
(`__BooleanYnAttributeConverters`).

See [[Attribute Converters]].

## Walk a hierarchy of one entity type

```java
@Entity
public class Category implements __SelfReferencing<Category> {

    @__SelfReferencingParent
    @ManyToOne(fetch = FetchType.LAZY, optional = true)
    @JoinColumn(name = "hierarchy_parent_id")
    private Category parent;

    @Nullable
    @Transient
    @Override
    public Category getHierarchyParent() {
        return __SelfReferencingUtils.parentOf(this);        // finds the member by its mark, not by name
    }
}
```

An entity whose own accessor already comes out as `getHierarchyParent()` implements the interface directly and never
goes near reflection. Where the children of an instance are a *sequence* rather than a set, implement
`__SelfReferencingOrdered` instead and mark the ordinal member too — and then the roots come back in order with
nothing to pass:

```java
final List<Category> roots =
        __SelfReferencingOrderedQueryUtils.selectRoots(entityManager, Category.class, Stream::toList);
```

See [[Self-Referencing Entities]].

## Bound something by a period of time

```java
@Access(AccessType.FIELD)                    // Hibernate infers this; EclipseLink requires it
@Entity
@Table(name = "subscription")
public class Subscription extends __MappedLocalDateInterval {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
}
```

```java
final var s = new Subscription();
s.setIntervalStart(LocalDate.of(2026, 1, 1));
s.setIntervalEnd(LocalDate.of(2026, 4, 1));   // exclusive, always

s.toString();                                 // [2026-01-01, 2026-04-01)
s.getTemporalAmount();                        // P3M
s.lengthIn(ChronoUnit.DAYS);                  // OptionalLong[90]
```

Two real `DATE` columns, either of them nullable for an open end, and the containment query is
`interval_start <= :t AND (interval_end IS NULL OR interval_end > :t)`. There is a class per `java.time` point type.
See [[Temporal Intervals]].

Where the bound type varies row to row — a histogram whose last bin has to be closed, a column fed from a PostgreSQL
range — [[Ordered Ranges]] carries it as data instead, at the cost of text columns and an encoding you have to get
right.

## Map a colour

```java
@Access(AccessType.FIELD)                    // Hibernate infers this; EclipseLink requires it
@Entity
@Table(name = "swatch")
public class Swatch extends __MappedRgba {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
}
```

```java
final var swatch = new Swatch();
swatch.setSrgb(1.0d, .0d, .0d);
swatch.setAlpha(.5d);

swatch.toModernRgbNotation();   // rgb(255 0 0 / 0.5)
swatch.toLegacyRgbNotation();   // rgba(255, 0, 0, 0.5)
swatch.toHexNotation();         // #ff000080
```

See [[Colour Mapped Superclasses]].

## Encrypt an attribute at rest

```java
@__EncryptedEntity
@Entity
@EntityListeners(MyEncryptionListener.class)
class MyEntity {

    @__EncryptedAttribute                                    // pairs with socialSecurityNumberEnc__ by name
    @Basic(optional = true)
    @Column(name = "social_security_number", nullable = true, insertable = false)
    private String socialSecurityNumber;

    @Basic(optional = true)
    @Column(name = "social_security_number_enc", nullable = true)
    private byte[] socialSecurityNumberEnc__;
}
```

`insertable = false` on the plaintext column is **required** and enforced. Read [[Attribute Encryption]] in full
before using this module — it has real constraints, including that reading an entity dirties it.

## Randomize and persist an entity in a test

```java
class FooRandomizer extends __Randomizer.___OfEasyRandom<Foo> {
    FooRandomizer() {
        super(Foo.class, List.of("id"));                     // leave the generated identifier alone
    }
}

class FooPersister extends __Persister<Foo> {
    FooPersister() {
        super(Foo.class);
    }
}
```

```java
final var foo = __PersisterUtils.newPersistedInstanceOf(entityManager, Foo.class);
```

See [[Test Support]].

## Building the repository

```shell
./mvnw test                              # Hibernate ORM 7.4 + Hibernate Validator 9.1 + Weld 6 (the defaults)
./_mvn_jakarta_ee_11.sh test             # all six supported provider × validator combinations
```

See [[Build and Profiles]] for why naming a single `-P` profile is almost always wrong here.
