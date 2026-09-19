# Attribute Converters

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more.converter`
**Dependencies (all `provided`):** `jakarta.persistence-api`, `jakarta.validation-api`, `org.jspecify:jspecify`

Building blocks for `jakarta.persistence.AttributeConverter`. The rest of this module is described in
[[Attribute Enums]], [[Self-Referencing Entities]] and [[Colour Mapped Superclasses]].

> **Moved in 0.5.5.** Every converter left `com.github.jinahya.persistence.more` for `…more.converter`, and
> `__StringAttributeConverter` became an interface. See [Upgrading to 0.5.5](#upgrading-to-055) at the bottom.

## Two axes

A converter is pinned by two independent things, and the package keeps them apart:

| Axis | Type | Fixes | Leaves open |
| --- | --- | --- | --- |
| column | `__StringAttributeConverter<X>` | the column is a `String` | the attribute |
| attribute | `__NumberAttributeConverter<X extends Number, Y>` | the attribute is a `Number` | the column |
| attribute | `__BooleanAttributeConverter<Y>` | the attribute is a `Boolean` | the column |
| attribute | `__BooleanYnAttributeConverter<Y>` | a `Boolean` stored as a legacy yes/no flag | the column type |

All four are interfaces carrying nothing, so a converter pinned on both axes implements one of each and still has its
single inheritance to spend elsewhere:

```java
public abstract class __NumberStringAttributeConverter<X extends Number>
        implements __StringAttributeConverter<X>, __NumberAttributeConverter<X, String> { … }
```

Every abstract contract sits alone in its file, and the concrete converters — the ones carrying `@Converter` and
registrable in a persistence unit — live in a `…Converters` holder per family.

## Registration

Only a concrete converter carries `@Converter`, and **every one of them declares `autoApply = false`**: naming it in
`@Convert`, or in `persistence.xml`, is what puts it to work. No abstract class here is annotated, and neither is
what `__AttributeConverterUtils.using(…)` returns — those are plain objects, for composing programmatically and
delegating to from a class which *is* registered.

The concrete converters are `public` with a `public` no-argument constructor, so they can be named directly in
`@Convert(converter = …)` without a subclass of your own.

## Numbers as text — `__NumberStringAttributeConverters`

| Class | Stored as |
| --- | --- |
| `OfBigDecimal` | `BigDecimal.toPlainString()` — never an exponent |
| `OfInteger` | `Integer.toString()` |
| `OfLong` | `Long.toString()` |
| `OfFloat` | widened to `BigDecimal`, then delegated to `OfBigDecimal` |
| `OfDouble` | widened to `BigDecimal`, then delegated to `OfBigDecimal` |

Each extends `__NumberStringAttributeConverter<X>`, the abstract class sitting on both axes. What the column holds is
what a person reading the table sees.

### Round-trip caveats for `OfFloat` / `OfDouble`

* The round trip is that of `BigDecimal.valueOf(double)` and **is not bit-exact for every value**.
* `NaN`, `Infinity` and `-Infinity` have no `BigDecimal` form. They bypass the delegate and are stored as the
  literal strings `"NaN"`, `"Infinity"`, `"-Infinity"`; these round-trip exactly.
* **Negative zero does not round-trip.** `BigDecimal` has no signed zero, so `-0.0` reads back as `0.0`.

`null` is passed through in both directions by every converter in this package.

## Dates and times — `__TemporalAccessorStringAttributeConverter`

A `java.time` value is stored in the ISO-8601 form its own type reads back — what `toString()` writes and
`parse(CharSequence)` reads — so the column is legible, sorts chronologically for every type of fixed width, and
carries no database-specific date/time semantics. Both directions have a default, so a subclass declares nothing but
its class.

`__TemporalAccessorStringAttributeConverters` holds the ten ready-made ones:

| Concrete converter | Column, e.g. |
| --- | --- |
| `OfInstant` | `2026-09-19T05:33:49Z` — always UTC |
| `OfLocalDate` | `2026-09-19` |
| `OfLocalDateTime` | `2026-09-19T14:33` — seconds and fraction omitted when zero |
| `OfLocalTime` | `14:33` — as above |
| `OfOffsetDateTime` | `2026-09-19T14:33+09:00` |
| `OfOffsetTime` | `14:33+09:00` |
| `OfZonedDateTime` | `2026-09-19T14:33+09:00[Asia/Seoul]` — the zone id in brackets |
| `OfYear` | `2026` |
| `OfYearMonth` | `2026-09` |
| `OfMonthDay` | `--09-19` — the leading `--` is part of the form |

**Reach for one of these deliberately.** Jakarta Persistence already maps `LocalDate`, `LocalDateTime`, `LocalTime`,
`OffsetDateTime`, `OffsetTime` and `Instant` to real date/time columns; `autoApply = false` keeps that from changing
by accident. The cases which earn a converter are a column shared with a system which reads ISO-8601, a type the
provider does not map (`Year`, `YearMonth`, `MonthDay`), or a `ZonedDateTime`, whose zone id no `TIMESTAMP` column
can hold.

`Month` and `ZoneOffset` are absent: both are `TemporalAccessor`s, and neither declares the `parse(CharSequence)`
the read defaults to.

### Giving it a formatter

Each concrete converter has a second constructor taking a `DateTimeFormatter`, and then the formatter is what writes
and reads the column. It has to be **lossless for the type**: whatever the formatter does not write cannot be read
back, so a pattern which drops a field the type carries makes the round trip fail, or quietly return a different
value.

Only the no-argument constructor is ever reached by a persistence provider — a converter is registered by class, and
nothing in `@Convert` or in `persistence.xml` can pass an argument. The formatter constructor is for holding the
converter directly (composed into another, or delegated to). Registering a *formatted* converter means subclassing
one of these and carrying `@Converter` on the subclass:

```java
@Converter(autoApply = false)
public class CompactDateConverter extends __TemporalAccessorStringAttributeConverters.OfLocalDate {

    public CompactDateConverter() {
        super(DateTimeFormatter.BASIC_ISO_DATE);   // 20260919
    }
}
```

The read side is where the formatter costs an extra step: the formatter parses the column, and the type's
`from(TemporalAccessor)` rebuilds the attribute out of what it produced — a `DateTimeFormatter` alone yields a bare
`TemporalAccessor`, not the attribute's own type. Either factory (`parse` without a formatter, `from` with one) is
resolved once, when the converter is constructed.

## Amounts of time — `__TemporalAmountStringAttributeConverter`

The same shape for `TemporalAmount`, with two concrete converters in
`__TemporalAmountStringAttributeConverters`: `OfDuration` (`PT48H`) and `OfPeriod` (`P2D`). Keeps the column legible
and independent of any database's interval type.

**There is deliberately no converter for `TemporalAmount` itself.** The two ISO-8601 forms overlap — `"P2D"` is a
valid `Duration` (of 48 hours) *and* a valid `Period` (of two days), and the two are not the same amount across a
daylight-saving boundary — so a column alone does not say which type wrote it. The attribute's declared type is what
settles it. Pick the converter which matches the attribute.

## Yes-or-no flags — `__BooleanYnAttributeConverters`

The `'Y'`/`'N'` pair a `CHAR(1)` column has carried since long before a database had a boolean type, and what makes
`where active = 'Y'` readable in a query written by hand. Two choices, crossed — the column type, and what becomes of
a value which is neither:

| | refuses what it does not recognize | reads it as `FALSE` |
| --- | --- | --- |
| `Character` column | `OfCharacter` | `OfCharacterLenient` |
| `String` column | `OfString` | `OfStringLenient` |

Every one of them reads case-insensitively, writes upper case, and leaves `null` as `null`. The column values are
exposed as `YES`/`NO` constants on each class.

A lenient converter is a **sibling** of its strict counterpart and not a subtype of it: the strict contract promises
to raise `IllegalArgumentException`, and something holding a strict converter is entitled to that.

`OfString` compares with `equalsIgnoreCase`, which is already false for a `String` of any other length — that is what
keeps `"YES"` from being read as a yes.

## Enums — `__AttributeEnumConverter`

The converter side of [[Attribute Enums]] lives here too; the enum side (`__AttributeEnum`) stays in the parent
package. Its four nested types (`__OfString`, `__OfNumber`, `__OfInteger`, `__OfLong`) are abstract, not registrable,
because a converter has to name its enum class and that class belongs to the consumer.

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

## Composing rather than writing

### `__ChainingAttributeConverter<T, U, V>`

Composes two converters through an intermediate type: the first maps `T` to `U`, the second maps `U` to `V`; reading
a column runs the same two converters in reverse.

```java
final AttributeConverter<T, V> converter = new __ChainingAttributeConverter<>(first, second);
```

It is a concrete `class`, so it can be used inline. Extend it when the composed converter has to be registered with
the persistence unit — a concrete subclass can carry `@Converter` and be named in `persistence.xml` or in
`@Convert`.

### `__AttributeConverterUtils`

```java
static <X, Y> AttributeConverter<X, Y> using(
        Function<? super X, ? extends Y> toDatabaseColumn,
        Function<? super Y, ? extends X> toEntityAttribute)
```

Builds a converter out of a pair of functions. The result is a plain object, not annotated `@Converter`; it is meant
to be composed programmatically, and to be delegated to from a converter class which *is* registered with the
persistence unit.

## Upgrading to 0.5.5

Two breaking changes land together, so that a call site is edited once rather than twice:

1. every converter moved from `com.github.jinahya.persistence.more` to `…more.converter`;
2. `__StringAttributeConverter` became an **interface**, so a class which `extends` it now `implements` it, and the
   numeric converters it used to nest moved to `__NumberStringAttributeConverters`.

A converter named in `persistence.xml` or in `@Convert` has to be renamed accordingly:

| Before 0.5.5 | 0.5.5 |
| --- | --- |
| `…more.__StringAttributeConverter$OfBigDecimal` | `…more.converter.__NumberStringAttributeConverters$OfBigDecimal` |
| `…more.__StringAttributeConverter$OfInteger` (and `OfLong`, `OfFloat`, `OfDouble`) | `…more.converter.__NumberStringAttributeConverters$…` |
| `…more.__StringAttributeConverter$OfNumber` | `…more.converter.__NumberStringAttributeConverter` (top level, abstract) |
| `…more.__JoinedStringAttributeConverter` | `…more.converter.__JoinedStringAttributeConverter` |
| `…more.__ChainingAttributeConverter` | `…more.converter.__ChainingAttributeConverter` |
| `…more.__AttributeConverterUtils` | `…more.converter.__AttributeConverterUtils` |
| `…more.__AttributeEnumConverter` | `…more.converter.__AttributeEnumConverter` |

`__AttributeEnum` and `__AttributeEnumUtils` did **not** move; they stay in `com.github.jinahya.persistence.more`.

## Testing your converters

`jinahya-persistence-more-test` ships abstract JUnit bases for exactly these types — see [[Test Support]].
