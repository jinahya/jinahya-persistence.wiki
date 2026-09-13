# Attribute Converters

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more`
**Dependencies (all `provided`):** `jakarta.persistence-api`, `jakarta.validation-api`, `org.jspecify:jspecify`

Building blocks for `jakarta.persistence.AttributeConverter`. The other half of this module is described in
[[Attribute Enums]] and [[Colour Mapped Superclasses]].

> **None of the abstract bases carries `@Converter`.** A concrete subclass has to declare it itself, or the
> persistence unit will not know about the converter. The concrete leaves under `__StringAttributeConverter` are the
> exception — they are annotated `@Converter(autoApply = false)` and can be used directly.

## `__StringAttributeConverter<X>`

The base for storing a value as a `String`, with ready-made converters for the `Number` types.

| Class | Stored as |
| --- | --- |
| `OfBigDecimal` | `BigDecimal.toPlainString()` — never an exponent |
| `OfInteger` | `Integer.toString()` |
| `OfLong` | `Long.toString()` |
| `OfFloat` | widened to `BigDecimal`, then delegated to `OfBigDecimal` |
| `OfDouble` | widened to `BigDecimal`, then delegated to `OfBigDecimal` |

`OfNumber<N extends Number>` is the abstract intermediate the four numeric leaves share.

### Round-trip caveats for `OfFloat` / `OfDouble`

* The round trip is that of `BigDecimal.valueOf(double)` and **is not bit-exact for every value**.
* `NaN`, `Infinity` and `-Infinity` have no `BigDecimal` form. They bypass the delegate and are stored as the
  literal strings `"NaN"`, `"Infinity"`, `"-Infinity"`; these round-trip exactly.
* **Negative zero does not round-trip.** `BigDecimal` has no signed zero, so `-0.0` reads back as `0.0`.

`null` is passed through in both directions by every converter here.

## `__JoinedStringAttributeConverter<X>`

Stores a whole `List` in one delimited column. Each element is converted by an element converter, joined with a
delimiter on the way out, and split on the way in. Order and duplicates are preserved in both directions.

```java
public __JoinedStringAttributeConverter(String delimiter, AttributeConverter<X, String> elementConverter)
```

`__OfStrings` is the nested convenience subclass for a `List<String>`, needing no element conversion:

```java
@Converter(autoApply = false)
public class TagsConverter extends __JoinedStringAttributeConverter.__OfStrings {
    public TagsConverter() {
        super(",");
    }
}
```

### What the delimiter means

* It is taken **literally**, not as a regular expression: it is `Pattern.quote`d for splitting, so `"|"` and `"."`
  mean what they look like they mean.
* An **empty** delimiter is rejected with `IllegalArgumentException`. It would break both directions —
  `contains("")` is always `true`, and `Pattern.quote("")` is `\Q\E`, which matches at every position, so a read
  would split a column into one element per character. A space, or a tab, is perfectly usable and stays allowed.

### What is rejected on write

`convertToDatabaseColumn(List)` throws `IllegalArgumentException` when

* an element converts to `null`, or
* an element converts to a value containing the delimiter, or
* the joined result does not split back into exactly what was joined.

The third check exists because a delimiter can also form **across the seam** between an element and the separator
that follows it, whenever a non-empty proper suffix of the delimiter equals one of its prefixes. Delimiter `"||"`
over `["|", "x"]` joins to `"|||x"`, which splits back into `["", "|x"]` — every element passes the second check and
the value is still lost. Rather than characterize that overlap analytically, the implementation splits the result and
compares.

### The one asymmetry

A delimited form cannot tell an empty list from a list holding a single empty element: both convert to an empty
column value, which converts back to the latter. The empty list is exempt from the round-trip check above for that
reason. Every other list survives a round trip *as far as this class is concerned* — whether the elements themselves
survive is the element converter's business.

`convertToEntityAttribute` splits with a negative limit, so trailing empty elements are kept, and returns a
modifiable `ArrayList`.

## `__ChainingAttributeConverter<T, U, V>`

Composes two converters through an intermediate type: the first maps `T` to `U`, the second maps `U` to `V`; reading
a column runs the same two converters in reverse.

```java
final AttributeConverter<T, V> converter = new __ChainingAttributeConverter<>(first, second);
```

Unlike the other bases here it is a concrete `class`, so it can be used inline. Extend it when the composed converter
has to be registered with the persistence unit — a concrete subclass can carry `@Converter` and be named in
`persistence.xml` or in `@Convert`.

## `__AttributeConverterUtils`

```java
static <X, Y> AttributeConverter<X, Y> using(
        Function<? super X, ? extends Y> toDatabaseColumn,
        Function<? super Y, ? extends X> toEntityAttribute)
```

Builds a converter out of a pair of functions. The result is a plain object, not annotated `@Converter`; it is meant
to be composed programmatically, and to be delegated to from a converter class which *is* registered with the
persistence unit.

## Testing your converters

`jinahya-persistence-more-test` ships abstract JUnit bases for exactly these types — see [[Test Support]].
