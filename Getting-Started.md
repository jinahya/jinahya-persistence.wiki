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

Available artifacts: `jinahya-persistence-utils`, `-more`, `-crypto`, `-more-test`. See [[Home]] for the current
released version. `jinahya-persistence-test-utils` is not published to Maven Central.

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
@Converter(autoApply = false)
public class TagsConverter extends __JoinedStringAttributeConverter.__OfStrings {

    public TagsConverter() {
        super(",");                                          // taken literally, not as a regex
    }
}
```

See [[Attribute Converters]].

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
