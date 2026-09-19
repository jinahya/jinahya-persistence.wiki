# Attribute Enums

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Packages:** `com.github.jinahya.persistence.more` (the enum side), `….more.converter` (the converter)

An enum constant declares the value actually written to the database, so the persisted form does not depend on
`Enum.name()` or, worse, on `Enum.ordinal()`. Constants can then be renamed or reordered without a migration.

Three types are involved: the interface `__AttributeEnum` and the lookup helper `__AttributeEnumUtils`, both in
`com.github.jinahya.persistence.more`, and the converter base `__AttributeEnumConverter`, which lives with the other
converters in `com.github.jinahya.persistence.more.converter` — **it moved there in 0.5.5**; see
[Upgrading to 0.5.5](Attribute-Converters#upgrading-to-055).

## `__AttributeEnum<SELF, ATTRIBUTE>`

One method:

```java
ATTRIBUTE attributeValue();
```

### The named subtypes

| Interface | Attribute type | Default `attributeValue()` |
| --- | --- | --- |
| `__OfString<SELF>` | `String` | `name()` |
| `__OfNumber<SELF, NUMBER extends Number>` | any `Number` | none |
| `__OfInteger<SELF>` | `Integer` | none |
| `__OfLong<SELF>` | `Long` | none |

`__OfString` is the only one with a default, and it is a trap worth naming: returning `name()` re-couples the
persisted value to the constant's name — the very coupling this package exists to break. **Override it in every
constant whose stored value should survive a rename.**

`__OfNumber` defines no default and cannot: the only numeric candidate, `ordinal()`, is exactly the coupling being
avoided.

### Why the numeric subtypes stop at `Integer` and `Long`

A constant is looked up by its attribute value through `equals`/`hashCode`, and the remaining common numeric types do
not behave under that contract the way a discriminator has to:

* `BigDecimal.equals` is scale-sensitive, so `1.0` and `1.00` are different keys — a lookup would depend on the scale
  the column and the driver happen to produce.
* `Double` and `Float` distinguish `0.0` from `-0.0`, report `NaN` equal to itself, and need not round-trip a column
  bit for bit.

`__OfNumber` stays generic over `NUMBER` regardless, so an enum with a genuine need can implement it with any
`Number` — knowingly, and without the convenience the named subtypes add.

### Helpers on the numeric subtypes

| Member | Notes |
| --- | --- |
| `__OfInteger.valueOfAttributeValue(Class<E>, int)` | boxes as `Integer`; a `Long` of the same value does **not** match |
| `__OfInteger.intValue()` | exact — nothing narrowed or rounded; throws `NullPointerException` naming the constant if the value is `null` |
| `__OfLong.valueOfAttributeValue(Class<E>, long)` | boxes as `Long`; an `Integer` of the same value does **not** match |
| `__OfLong.longValue()` | as above |

## `__AttributeEnumConverter<E, ATTRIBUTE>`

In `com.github.jinahya.persistence.more.converter`. An abstract `AttributeConverter<E, ATTRIBUTE>`; all four nested
types are abstract, and not registrable, because a converter has to name its enum class and that class belongs to the
consumer. A subclass only names its enum class; the conversion is
`attributeValue()` on the way out and a lookup of the constant carrying that value on the way in.

| Class | Constructor |
| --- | --- |
| `__OfString<E>` | `(Class<E> enumClass)` |
| `__OfNumber<E, N>` | `(Class<E> enumClass, Class<N> numberClass)` |
| `__OfInteger<E>` | `(Class<E> enumClass)` |
| `__OfLong<E>` | `(Class<E> enumClass)` |

`null` passes through in both directions. `convertToEntityAttribute` throws `IllegalArgumentException` when the
column value is not an instance of the declared attribute class, or when no constant carries it.

**This class is not annotated `@Converter`.** A concrete subclass has to carry that annotation itself.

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

@Converter(autoApply = true)
public class StatusConverter extends __AttributeEnumConverter.__OfInteger<Status> {

    public StatusConverter() {
        super(Status.class);
    }
}
```

## `__AttributeEnumUtils`

### Single class

| Method | Result |
| --- | --- |
| `Optional<E> find(Class<E>, A attributeValue)` | empty when no constant carries the value |
| `E valueOf(Class<E>, A attributeValue)` | throws `IllegalArgumentException` instead |

`valueOf` mirrors `Enum.valueOf(Class, String)` and fails the same way. Use `find` where a value with no matching
constant is an ordinary outcome — which is what to expect from a value read out of a database column.

### Several classes, searched in order

| Method | Result |
| --- | --- |
| `Optional<E> find(List<Class<? extends E>>, A attributeValue)` | first match wins |
| `E valueOf(List<Class<? extends E>>, A attributeValue)` | throws when none has one |

Every class is validated *before* any of them is searched, so an invalid class in the list is reported whether or not
an earlier class happens to match first. Two classes sharing an attribute value resolve differently depending on the
order of the list.

### How the lookup is backed, and when it fails

The constants of each enum class are indexed by attribute value into a map, built **once per enum class** and held by
a `ClassValue`, so neither the map nor the class outlives the other and a redeployed application does not leak its
class loader. The alternative — scanning `getEnumConstants()` — allocates a defensive copy and costs `O(n)` on every
call.

The map is built and validated on the first lookup. An enum therefore fails on its **first use**, rather than
resolving to whichever constant happens to be declared first, when

* the class is not an enum class, or
* any constant's `attributeValue()` is `null`, or
* two constants carry the same attribute value.

All three raise `IllegalArgumentException`. The attribute value is matched by `equals`, so its type has to implement
`hashCode()` consistently with it.

## Testing

`jinahya-persistence-more-test` provides `__AttributeEnum_Test` (no `null`, no duplicates) and
`__AttributeEnumConverter_Test` (which also round-trips every constant through its converter). See [[Test Support]].
