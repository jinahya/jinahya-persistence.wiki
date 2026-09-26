# Attribute Converters

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more.converter`
**Dependencies (all `provided`):** `jakarta.persistence-api`, `jakarta.validation-api`, `org.jspecify:jspecify`

Building blocks for `jakarta.persistence.AttributeConverter`. The rest of this module is described in
[[Attribute Enums]], [[Self-Referencing Entities]], [[Colour Mapped Superclasses]], [[Temporal Intervals]] and
[[Ordered Ranges]].

> **Moved in 0.5.5.** Every converter left `com.github.jinahya.persistence.more` for `…more.converter`, and
> `__StringAttributeConverter` became an interface. See [Upgrading to 0.5.5](#upgrading-to-055) at the bottom.

## Two axes

A converter is pinned by two independent things, and the package keeps them apart:

| Axis | Type | Fixes | Leaves open |
| --- | --- | --- | --- |
| column | `__StringAttributeConverter<X>` | the column is a `String` | the attribute |
| column | `__LongAttributeConverter<X>` | the column is one integral number — a `BIGINT` | the attribute |
| attribute | `__NumberAttributeConverter<X extends Number, Y>` | the attribute is a `Number` | the column |
| attribute | `__BooleanAttributeConverter<Y>` | the attribute is a `Boolean` | the column |
| attribute | `__BooleanYnAttributeConverter<Y>` | a `Boolean` stored as a legacy yes/no flag | the column type |

All five are interfaces carrying nothing, so a converter pinned on both axes implements one of each and still has its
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

## Dates and times as numbers

*New in `0.5.5`.* `__TemporalAccessorLongAttributeConverter` stores a `java.time` value as **the one integral
coordinate its own type is measured by** — a count of nanoseconds since midnight, a count of days since the epoch —
so the column is compact, exact to the last digit the type carries, and identical on every database, which a `TIME`
or `TIMESTAMP` column is not.

Where the text form defaults both directions for every type it serves, this one cannot: `java.time` spells every type
with `toString()` and reads it back with `parse(CharSequence)`, and there is no such pair for numbers. Each type is
measured by a coordinate of its own, under its own name, and nothing declares them in common — so a subclass names
the two functions, and no reflection is involved.

`__TemporalAccessorLongAttributeConverters` holds **two**, and the shortness of the list is the point:

| Concrete converter | Column holds | Round trip |
| --- | --- | --- |
| `OfLocalTime` | `toNanoOfDay()` — `0` at midnight, `86,399,999,999,999` at `LocalTime.MAX` | `ofNanoOfDay(long)`, exact to the nanosecond |
| `OfLocalDate` | `toEpochDay()` — `0` on 1970-01-01, negative before it | `ofEpochDay(long)`, exact |

Both need a `BIGINT` — the first certainly, the second for its full range, though every date up to the year 9999 fits
an `INTEGER` with room to spare.

**`OfLocalTime` is the one which solves a real portability problem.** Oracle has no `TIME` type at all, and a
`LocalTime` lands there in a `TIMESTAMP` carrying a dummy date; elsewhere the column keeps whole seconds by default,
since `@Column`'s `secondPrecision` defaults to storing no fractional seconds and not every provider and dialect
honour a different value. An exact 64-bit integer column exists on every database — Oracle spells it `number(19,0)` —
and it holds the full precision. `OfLocalDate` is *not* a workaround: a `DATE` column has no portability problem to
solve. Use it where a schema already counts days, or where the arithmetic wanted is subtraction rather than a date
function.

### Why the list is only two long

The encoding has to be both **increasing** and **lossless**, and few types have one that is.

* `LocalDateTime` is a *pair* rather than a coordinate. Flattening it needs an epoch chosen from outside the type,
  and the obvious flattening — `epochDay` scaled up plus `nanoOfDay` — overflows a `long` outside roughly 1678 to
  2262. A schema which wants it numeric should say which epoch and which scale it means, in its own converter.
* `Instant` has `toEpochMilli()`, which is increasing and is **not** lossless: it drops everything below a
  millisecond. An `Instant` column also has nothing wrong with it on any database, which is the other half of the
  reason.
* `OffsetDateTime` and `ZonedDateTime` carry an offset or a zone, which no single number holds alongside the moment.

**Order** matters because a column of these is stored to be compared — `start <= :t AND end > :t` against an ordinary
index — and an encoding which reorders anything makes every such comparison wrong, silently. A packed decimal such as
`20260920` happens to hold; an encoding which puts a component in front of a more significant one does not.

### Amounts of time as numbers

`__TemporalAmountLongAttributeConverters` holds exactly one, `OfDuration`, and the reason there is only one is the
whole content of the class: `TemporalAmount` has two implementations in `java.time`, and only `Duration` can be
reduced to a number that orders.

The column holds `Duration.toNanos()`, and `Duration.ofNanos(long)` reads it back exactly, negative durations
included. A longer duration is a larger number and a negative one a smaller, which is the same order
`Duration.compareTo` gives.

**The range is ±292 years, and passing it throws.** `toNanos()` raises an `ArithmeticException` where the value does
not fit a `long`, so a duration measured in centuries cannot use this converter. That is the price of one ordered
column, and it is the right trade for every duration a schema is likely to hold — an SLA, a session length, a billing
increment. Where the value can be that large and does not have to be compared,
`__TemporalAmountStringAttributeConverters.OfDuration` stores any `Duration` at all. The column has to be a `BIGINT`:
one second is already `1,000,000,000`.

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
