# Ordered Ranges

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more.orderedrange`
**Types:** `__BoundType`, `__RangeBounds`, `___OrderedRange<C>`, `__MappedOrderedRange<C>`

A range is two ends over a totally ordered domain, each of which may be absent, and each of which, when present,
either includes its endpoint or does not. This package stores one in two text columns, **with the bound type as data
rather than as schema**.

> **New in the working tree (`0.5.5-SNAPSHOT`).** Nothing of this package is in the published `0.5.4` artifacts. The
> package was named `range` briefly before being renamed for what bounds it.

**Read the last section before adopting this.** If the bound type is in fact uniform for a column — and for most
schemas it is — [[Temporal Intervals]] is the better tool, and this one is the wrong one.

## The concept, which is nine shapes

Each end has **three** states, not four, because an absent endpoint has nothing for *open* or *closed* to apply to:
absent, present-and-open, present-and-closed. Three by three is nine, and all nine are expressible here,
independently, row by row:

```
(,)   (,b)   (,b]   (a,)   (a,b)   (a,b]   [a,)   [a,b)   [a,b]
```

## Why the bound type is data

It would be tempting to fix it per column, and for most schemas it would be right: a bookings column is `[)` in every
row. It is not right in general, and two cases settle it.

**Histogram bins** are half-open except the last, which must be closed so the maximum falls somewhere — one column
pair, mixed bounds. And on a continuous axis that last bin **cannot** be rewritten half-open, because there is no
next value after the maximum. That rewrite, `[a,b]` to `[a,b+1)`, is available only on a discrete domain, which is
exactly why PostgreSQL canonicalizes `daterange` and `int4range` and refuses to canonicalize `tstzrange` and
`numrange`. A column populated from a PostgreSQL range carries whatever bounds it was written with, for the same
reason.

So each end records its own bound type, and **`__BoundType` — not the pair — is the primitive**. `__RangeBounds`
remains as the derived pair, for the notation and for the rules that genuinely concern both ends at once.

### `__BoundType`

```java
public enum __BoundType {
    CLOSED('[', ']'),
    OPEN('(', ')');
}
```

| Member | |
| --- | --- |
| `char getLowerCharacter()` / `getUpperCharacter()` | the marker this bound type writes at each end |
| `static __BoundType ofLowerCharacter(char)` / `ofUpperCharacter(char)` | the reverse, for reading a cut back |

### `__RangeBounds`

The four combinations, as a derived pair: `CLOSED` (`[]`), `CLOSED_OPEN` (`[)`), `OPEN_CLOSED` (`(]`), `OPEN`
(`()`). `of(lower, upper)` pairs two bound types; `getNotation()` writes the two characters.

It describes only the **bounded** shapes. An absent end has a `null` bound type, so a range with one is not one of
the four, and `___OrderedRange.getRangeBounds()` answers `null` for it.

## What a row looks like

Two columns, and each holds a **cut** rather than a value: the encoded endpoint followed by one character saying
whether that endpoint belongs to the range. `NULL` is an absent endpoint.

```
range_lower   range_upper    means
-----------   -----------    ------------------------
2026-01-01[   2026-04-01)    [2026-01-01, 2026-04-01)
0090.00[      0100.00]       [90, 100]
NULL          0100.00]       (, 100]
NULL          NULL           (,)
```

An absent end has a `null` bound type, **always** — which is how the combination PostgreSQL has to normalize away, a
missing bound declared inclusive, is kept *unwritable* here rather than corrected after the fact.

## What it costs, and it is not nothing

A column carrying an endpoint *and* a marker holds two facts, and no `DATE` or `NUMERIC` can carry the second. So:

* **the columns are text**, and
* **the database no longer validates the values**, and
* **the endpoint encoding has to be order-preserving**, or every predicate answers the wrong rows — silently.

That last one is the contract a consumer takes on, and it is stated in full on `__MappedOrderedRange.encode`.

## The marker trails, and that is not cosmetic

One character, **after** the encoded endpoint, never before. A constant-width suffix shifts every key equally, so the
column still sorts by the endpoint. A leading bracket would not: `(` is `0x28` and `[` is `0x5B`, so `(2026-01-01`
would sort before `[1999-01-01` and the column could answer no range query at all.

Reading is **total**, whatever the endpoint encodes to — the last character is always the marker, everything before
it is always the value — so an encoding which itself ends in a bracket, or which is the empty string, still parses.
That is what position-pinning buys over any in-band separator.

## Containment in SQL

One asymmetry falls out of the ASCII, and it is worth knowing before writing a query.

The **upper** half is a plain comparison, because the two upper characters already sort in cut order: `)` is `0x29`
and `]` is `0x5D`, and an exclusive end does come before an inclusive one.

```sql
range_upper > :t || ')'
```

The **lower** half is not, because the two lower characters sort the wrong way round: `(` precedes `[`, where a
closed lower bound starts *earlier* than an open one. So it takes the index-usable comparison plus a recheck, which
only touches rows sitting exactly on the boundary.

```sql
range_lower <= :t || '[' AND (range_lower < :t || '(' OR range_lower LIKE '%[')
```

Each half guarded with `IS NULL` for an absent endpoint, as everywhere else here.

## `___OrderedRange<C extends Comparable<? super C>>`

| Member | Answers |
| --- | --- |
| `C getRangeLower()` / `getRangeUpper()` | the endpoint; `null` when that end is absent |
| `__BoundType getLowerBoundType()` / `getUpperBoundType()` | whether that endpoint belongs to the range; `null` when it is absent |
| `__RangeBounds getRangeBounds()` | the pair, for a bounded range; `null` otherwise |
| `boolean isBounded()` | whether neither end is absent |
| `boolean isEmpty()` | whether the range contains no value at all |
| `boolean contains(C value)` | honouring each present bound's own bound type |

Bound by `Comparable` **alone**, which is the whole difference from an interval. That admits what an interval cannot
be: `Duration`, an *amount* rather than a point; and `BigDecimal`, `Integer`, `String`, which have no axis at all.

`java.time.Period` is admitted by neither — it is not `Comparable`, because `P1M` and `P30D` have no defined order.

## `__MappedOrderedRange<C>` — the mapped superclass

```java
@Access(AccessType.FIELD)
@MappedSuperclass
public abstract class __MappedOrderedRange<C extends Comparable<? super C>> implements ___OrderedRange<C> { … }
```

| | |
| --- | --- |
| Attributes | `rangeLower`, `rangeUpper` — **cannot be renamed** |
| Columns | `range_lower`, `range_upper` (`COLUMN_NAME_RANGE_LOWER` / `…_UPPER`) — defaults, overridable |
| Abstract | `protected String encode(C value)`, `protected C decode(String encoded)` |
| Setters | `setRangeLower(C)` / `setRangeUpper(C)`, and a two-argument form taking a `__BoundType` |

The one-argument setters write `[start, end)` — the convention everything nearby has settled on. **That default is a
convenience and not a claim about the range.** Where the bound type is part of what the data says — which is the case
this class exists for — use the two-argument form and say it.

The cut is composed **in the setter**, not at flush time. That is deliberate: a cut built in a `@PrePersist` or
`@PreUpdate` callback would leave the mapped column unchanged when a caller modified the range, so the provider would
see no dirty attribute, issue no `UPDATE`, and never reach the callback — the change would be lost silently.

### The encoding contract

`encode` must be **order-preserving**: for any two endpoints `a` and `b`, `a.compareTo(b)` and the comparison of
their encoded forms must agree in sign.

It must also be **prefix-free**, which fixed width gives and monotonicity alone does not. The marker trails the
value, so where one text is a proper prefix of another the marker itself falls into the comparison and can invert it
— `"A"` and `"AB"` give the cuts `"A]"` and `"AB)"`, and `]` at `0x5D` beats `B` at `0x42`. The empty string is a
prefix of everything, so `""` encodes to the cut `"["` and sorts after `"A]"`. **Encoding `String` endpoints as
themselves is the case to watch.**

| Domain | Cost |
| --- | --- |
| a fixed-width ISO form — `LocalDate`, `YearMonth` | free |
| numbers | real work: a fixed width *and* a sign scheme. `"9"` sorts above `"10"`, and `"-5"` above `"0003"` |
| a form whose width varies | not available at all — which rules out `Year.toString()` and `Duration.toString()` |

**Nothing checks it.** A sample of one pair per row cannot verify a contract over a domain, and it would compare by
UTF-16 code unit where the column compares by its collation — so it would give confidence it had not earned. Verify
an encoder in a test *of the encoder*, over the values it will actually see.

### Two things the column must be

**`VARCHAR`, not `CHAR`.** A `CHAR(n)` column is blank-padded on storage, so PostgreSQL and Oracle return
`2026-01-01[` with trailing spaces and the last character is no longer the marker. MySQL strips them again on the way
out and happens to survive, which is worse: the same schema then works on one database and not another. Reading such
a column fails loudly here — the marker lookup rejects `' '` — but the message names the character, not the cause.
The mapping asks for no `columnDefinition`, so every provider defaults to `varchar`; an `@AttributeOverride` which
changes that breaks parsing.

**A character set which covers the endpoints.** Storage and retrieval are exact whatever the collation — collation
decides comparison, not what comes back — but the charset decides what can be held at all. MySQL's `utf8` is the
three-byte form and cannot store a supplementary character; `utf8mb4` can. That is the decision which loses data.

### One thing the schema must declare

A character column is ordered by its **collation**, and everything here compares by UTF-16 code unit. Under a
case-insensitive or locale-aware collation the two disagree, which for these columns is a **correctness bug** rather
than a nuisance. Declare them binary or deterministic — `COLLATE "C"` on PostgreSQL, a `_bin` collation on MySQL.

That is necessary and, for text which is not pure ASCII, not quite sufficient: a binary collation orders by code
point where Java orders by UTF-16 code unit, and the two invert above the surrogate block. Parsing is unaffected —
the marker is one ASCII code unit at a pinned position, so `가나다]` and a surrogate pair both read correctly — but the
ordering contract needs the care above.

### Access type

`@Access(AccessType.FIELD)` is **forced**, for the reason [[Temporal Intervals]] and
[[Colour Mapped Superclasses]] force it: an entity which puts its `@Id` on a getter would otherwise flip this
hierarchy to property access, and the `@Transient` accessors here — `isBounded()`, `isEmpty()`,
`getLowerBoundType()` and the rest, all shaped exactly like JavaBeans properties — would then be taken for columns
while the two real ones went unmapped.

**An entity extending this class should declare `@Access(AccessType.FIELD)` too**: Hibernate infers it, EclipseLink
does not. The embeddable form below is what forces the issue — EclipseLink walks the mapped-superclass chain of an
`@Embeddable` and has been seen to fail where a link in that chain has no access type of its own.

## Using one

```java
@Embeddable
@Access(AccessType.FIELD)
public class DateRange extends __MappedOrderedRange<LocalDate> {

    @Override
    protected String encode(final LocalDate value) {
        return value.toString();                 // fixed width, ISO — order-preserving for free
    }

    @Override
    protected LocalDate decode(final String encoded) {
        return LocalDate.parse(encoded);
    }
}
```

```java
final var r = new DateRange();
r.setRangeLower(LocalDate.of(2026, 1, 1));                          // closed, by default
r.setRangeUpper(LocalDate.of(2026, 4, 1), __BoundType.CLOSED);      // said explicitly

r.getRangeBounds();        // CLOSED — "[]"
r.contains(LocalDate.of(2026, 4, 1));   // true, because the upper bound is closed
```

### Two ranges in one table

An entity extends this class and gets **one** range, because a `@MappedSuperclass` is inherited once. A table
carrying two needs the embeddable form above, embedded as many times as wanted, each with its own
`@AttributeOverride` pair:

```java
@Entity
public class Reservation {

    @Embedded
    @AttributeOverride(name = "rangeLower", column = @Column(name = "stay_lower"))
    @AttributeOverride(name = "rangeUpper", column = @Column(name = "stay_upper"))
    private DateRange stay;

    @Embedded
    @AttributeOverride(name = "rangeLower", column = @Column(name = "hold_lower"))
    @AttributeOverride(name = "rangeUpper", column = @Column(name = "hold_upper"))
    private DateRange hold;
}
```

Which settles what this class may fix and what it may not. **The column names are defaults** — a downstream with two
ranges replaces both pairs, and `range_lower` is then never written to a schema at all. **The attribute names are the
opposite**: `rangeLower` and `rangeUpper` are declared here and cannot be renamed, so they are what an
`@AttributeOverride` and every query path must spell exactly.

## Range or interval?

| | [[Ordered Ranges]] | [[Temporal Intervals]] |
| --- | --- | --- |
| Bound by | `Comparable` alone | `Temporal & Comparable` — points on an axis |
| Bounds | per row, all nine shapes | fixed `[start, end)` |
| Columns | two `VARCHAR` cuts | two typed columns — a real `DATE` |
| Length | none — there is no axis | a value, measured from the points |
| Database validates | no | yes |
| Encoding contract | yours to satisfy and to test | none |

**If the bound type is uniform for a column, this package is the wrong tool.** Two plain typed columns say it
better. Reach for this one when the bound type genuinely varies row to row, or when the domain has no axis for an
interval to live on.

## See also

* [[Temporal Intervals]] — the other half of the pair
* [PostgreSQL range types](https://www.postgresql.org/docs/current/rangetypes.html) — the design this one is
  measured against
* [[Known Limitations]]
