# Temporal Intervals

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more.temporalinterval`
**Types:** `___TemporalInterval<T>`, `___DiscreteInterval<T>`, `___MappedTemporalInterval<T>`, and seven
`__Mapped…Interval` classes

Mapped superclasses for an interval on a temporal axis — `[start, end)`, either bound optional, one class per
`java.time` point type, each measuring in the amount natural to it. Bound by `Temporal`, so the *length* of an
interval is itself a value.

> **New in the working tree (`0.5.5-SNAPSHOT`).** Nothing of this package is in the published `0.5.4` artifacts. The
> package was named `interval` briefly before being renamed for what bounds it; if you have a snapshot that spells it
> that way, it is older than this page.

For a range over something merely `Comparable`, with per-row open/closed bounds, see [[Ordered Ranges]] — the two
packages look similar and answer different questions. The last section here says which to pick.

## One convention, fixed

An interval runs from an **inclusive start** to an **exclusive end**, and that is not a per-instance choice.

A closed upper bound does not exist on a continuous axis: any attempt to write one is exact only at whatever
precision happens to be in play, so `23:59:59.999` means one thing against a `TIME(3)` column and another against a
`TIME(6)`. The half-open form ends at the next point exactly, and lets adjacent intervals meet with neither gap nor
overlap. `java.time` names its own parameters `startInclusive`/`endExclusive` throughout, SQL:2011 defines its
`PERIOD` as closed-open, and PostgreSQL canonicalizes every discrete range type to `[)`.

The consequence for a schema is the point of the package: **an interval is two columns and nothing else.** There is
no bound token to store and nothing to canonicalize, so a containment reads

```sql
interval_start <= :t AND interval_end > :t
```

and uses an ordinary index.

Either point may be absent — *in effect from a date, with no end decided* — and an absent point is simply `NULL` in
its column. That is not an exception to the convention: where there is no point, there is nothing to include or to
exclude. It is the `IS NULL` half of a query that honours it which is easy to forget:

```sql
interval_start <= :t AND (interval_end IS NULL OR interval_end > :t)
```

### Points, not amounts

Of the three self-contained forms ISO 8601-1:2019 gives an interval in clause 4.4 — start and end, start and
duration, duration and end — only the first can express an absent bound at all, and only it derives the other two
without ambiguity. Calendar arithmetic does not run backwards, so a stored amount and a stored point disagree about
the third value across a month boundary. The two points are what is kept; an amount is measured from them when asked
for.

## The interfaces

### `___TemporalInterval<T extends Temporal & Comparable<? super T>>`

An interval has to say two things: that its start is not after its end, which needs its two points **ordered**; and
how long it is, which needs them **measurable against each other**. Hence the double bound. The order is written
`Comparable<? super T>` because `LocalDate` and its siblings compare against their `Chrono` interfaces rather than
against themselves.

| Member | Answers |
| --- | --- |
| `T getIntervalStart()` | the point the interval contains; `null` for no lower bound |
| `T getIntervalEnd()` | the point the interval does not contain; `null` for no upper bound |
| `boolean isBounded()` | whether neither point is absent — compares nothing, so no point type can make it wrong |
| `boolean isEmpty()` | bounded and the two points compare equal |
| `boolean contains(T point)` | not before the start and before the end; an absent bound holds |
| `TemporalAmount getTemporalAmount()` | the length, as the amount the point type measures in; `null` when either point is absent |
| `OptionalLong lengthIn(TemporalUnit unit)` | the whole length counted in one unit; empty when either point is absent |

`getTemporalAmount()` is the one derived value which is not a convenience: the two points are kept *instead* of an
amount, so the amount has to be obtainable from them. Each concrete class narrows the return type to what its axis
actually measures in.

**`lengthIn` is not `getTemporalAmount()` said differently.** An amount is a composite — a `Period` of `P1M2D`
answers `2` for `DAYS`, because two days is its day *component* — where `lengthIn(DAYS)` answers the whole length
counted in days.

An **empty** interval is a legitimate shape, not a violation: its start is not after its end, and it contains no
point.

### `___DiscreteInterval<T>`

Implemented by a point type whose points are a fixed step apart — a date, a month, a year — and only by those.

| Member | Answers |
| --- | --- |
| `TemporalUnit getGranularity()` | the step between two adjacent points |
| `T getIntervalEndInclusive()` | the point before the end |

Only a discrete axis has a predecessor to step back to, and only it can say how many steps long an interval is. On a
continuous axis the point before the end is whatever precision is in play — exactly the substitution the half-open
convention exists to refuse — so `__MappedInstantInterval` and its continuous siblings do **not** implement this.

That is why the interface is worth having: discreteness is a property of a point type, not a coincidence of which
classes happen to declare a method, and stating it as a type lets a caller accept any discrete interval.

## `___MappedTemporalInterval<T>` — the mapped superclass

```java
@Access(AccessType.FIELD)
@MappedSuperclass
public abstract class ___MappedTemporalInterval<T extends Temporal & Comparable<? super T>>
        implements ___TemporalInterval<T> { … }
```

| | |
| --- | --- |
| Attributes | `intervalStart`, `intervalEnd` — **cannot be renamed** |
| Columns | `interval_start`, `interval_end` (`COLUMN_NAME_INTERVAL_START` / `…_END`) — defaults, overridable |
| Both | `@Basic(optional = true)`, nullable, insertable, updatable |
| `toString()` | `[start, end)`, with an absent bound shown as `null` |

Both providers resolve the type variable off the concrete subclass; Hibernate and EclipseLink have each been run
against an entity extending the hierarchy and against an `@Embeddable` embedded twice.

### Why every name is prefixed

`END` closes a `CASE` in the SQL standard and `START` is reserved alongside it; both are reserved in H2, PostgreSQL,
MySQL, MariaDB, Oracle, SQL Server, DB2 and HSQLDB, as is `INTERVAL` by itself. Gluing them together is what makes
them ordinary identifiers.

The *attributes* are prefixed for a second reason: they are what a query names, and `END` is reserved in the query
language too. Both providers happen to accept `i.end` in a path expression today, which would have been leaning on
leniency rather than on the grammar.

### The order of the two points is not validated

Nothing here rejects an interval whose start is after its end. **This is a change** — the class used to carry an
`@AssertTrue` for it.

The reasoning: a reversed pair is data the caller wrote, and what a schema does about it is the schema's business.
Bean Validation runs only where a persistence unit is wired for it, so the constraint was never a guarantee — it was
a default policy, imposed on consumers who had not asked for one and silently absent for the rest.

What to know before deciding to do nothing about it:

* A reversed interval is **inert under containment**: `interval_start <= :t AND interval_end > :t` matches no `:t`.
* It is **not inert under overlap** — the usual test, `a.start <= b.end AND b.start <= a.end`, reports a reversed
  interval as overlapping things it cannot overlap.
* `MIN(interval_start)` / `MAX(interval_end)` widen silently around one.

Where enforcement is wanted, the database is the better place for it, and these column types make it available:

```sql
CHECK (interval_start IS NULL OR interval_end IS NULL OR interval_start <= interval_end)
```

That holds for every writer, including one which never loads this class — which the constraint it replaces did not.

### No `equals` / `hashCode`

Deliberately. Both columns are mutable and neither is an identifier, so value equality would change under a setter
and take an instance's position in a hash-based collection with it. Identity belongs to the entity which extends this
class.

### Access type

`@Access(AccessType.FIELD)` is **forced**, and every mapped superclass in the hierarchy carries it. An entity which
puts its `@Id` on a getter would otherwise flip the hierarchy to property access, and the `@Transient` accessors
inherited from `___TemporalInterval` — `isBounded()`, `isEmpty()`, both shaped exactly like JavaBeans properties —
would be taken for columns of their own.

**An entity extending one of these classes should declare `@Access(AccessType.FIELD)` too**: Hibernate infers it,
EclipseLink does not. The embeddable form below is what forces the issue — EclipseLink walks the mapped-superclass
chain of an `@Embeddable` and fails with a `NullPointerException`, in
`EmbeddableAccessor.preProcessMappedSuperclassMetadata`, where any link in that chain has no access type of its own.

## The concrete classes

One per point type, each fixing the amount its axis measures in.

| Class | Point type | Column | Length as | Discrete |
| --- | --- | --- | --- | --- |
| `__MappedLocalDateInterval` | `LocalDate` | `DATE` | `Period` | yes (`DAYS`) |
| `__MappedLocalTimeInterval` | `LocalTime` | `TIME` | `Duration` | no |
| `__MappedLocalDateTimeInterval` | `LocalDateTime` | `TIMESTAMP` / `DATETIME` | `Duration` | no |
| `__MappedInstantInterval` | `Instant` | an instant column | `Duration` | no |
| `__MappedOffsetDateTimeInterval` | `OffsetDateTime` | an instant column | `Duration` | no |
| `__MappedYearInterval` | `Year` | `INTEGER` | `Period` of whole years | yes (`YEARS`) |
| `__MappedYearMonthInterval` | `YearMonth` | `VARCHAR(7)`, converted | `Period` of years and months | yes (`MONTHS`) |

A database offers two kinds of column for a point in time and no more: a **local reading**, which is what a clock
said and carries no zone (`DATE`, `TIME`, `TIMESTAMP`), and an **instant**, which is a point on the timeline
(`timestamp with time zone`, `datetimeoffset`). Each class fixes a point type for one of them and adds nothing else.

Two notes worth carrying:

* `__MappedLocalDateTimeInterval` measures elapsed nanoseconds **as though no daylight-saving transition ever
  happened**, because a local point type has no zone for one to belong to.
* `__MappedLocalTimeInterval`'s axis is a day and **does not wrap**, so a span across midnight is two rows. It is
  also the least portable column here — Oracle has no `TIME` type, and elsewhere the column keeps whole seconds by
  default. The class works the conversion case through; see
  [Dates and times as numbers](Attribute-Converters#dates-and-times-as-numbers).

### Coarser axes: a year, a month

`__MappedYearInterval` and `__MappedYearMonthInterval` bound an interval at a granularity coarser than a day.
`[2026, 2029)` covers three years and `[2026-01, 2026-04)` three months, half-open exactly as everywhere else.

**When they are right.** When the thing being bounded genuinely changes only at a year or a month boundary, and the
day it changes on is not a fact the schema holds: a tax or fiscal year, the edition of a standard, an annually
published rate table; a billing or statement period, a payroll run, a monthly reporting window, the validity of a
card.

**When they are not.** As soon as the answer to *from when in 2026* exists. A coarse bound is a claim that the
boundary genuinely falls between years or between months; widening a date to fit one **throws the day away** rather
than rounding it. A schema which stores a year because the day is inconvenient has lost the day, not simplified it.

**They are stored differently from each other, and neither by accident.**

* `Year` is a basic type as of Jakarta Persistence 3.2 and maps to an `integer` column. It keeps a number because
  `Year.toString()` writes `"999"` and `"2026"` at different widths — a year stored as text sorts the shorter one
  last and answers a containment wrongly for any year before 1000.
* `YearMonth` is *not* a basic type. Unconverted it falls through to the rule for a `Serializable` type and lands in
  the column **as bytes** — `varbinary`, `bytea`, `raw` — with nothing reporting it, and two columns of bytes cannot
  answer a containment. So the class carries a `@Convert` to the ISO `uuuu-MM` form, seven characters wide for every
  year and therefore chronologically sorted. It is the one class here whose conversion is not a schema preference but
  the difference between an interval and two blobs.

### The zone-carrying types

To a database, an interval of `OffsetDateTime` is the same interval as one of `Instant`: the same column, the same
index, compared the same way. Every SQL type these map to compares by the instant alone, so an offset is payload the
column happens to carry rather than part of what an interval is. **Where the point type is a free choice, use
`__MappedInstantInterval`.**

`__MappedOffsetDateTimeInterval` exists for where it is not, and it earns its place by correcting something.
`OffsetDateTime.compareTo` compares the instant and then falls through to the local value, so two spellings of one
moment compare as distinct — where the column calls them equal. Inheriting anything decided on the natural order
would read an interval whose two ends name the same instant in different offsets as merely *short* rather than
*empty*. That class overrides emptiness and containment to compare instants, and that override is the whole of it.

What comes back from such a column is reliably the same moment and not reliably the same offset: H2, Oracle and SQL
Server keep the offset, PostgreSQL renders a stored UTC value in the session's zone, and MySQL and DB2 keep none. An
application needing the offset it wrote should give it a column of its own.

### The two types with no class

* **`ZonedDateTime`** — the zone does not survive. Written as `Europe/Paris` it reads back as `+02:00`: the moment is
  kept and the zone dropped, silently, so the attribute's type promises something the column cannot hold. Keeping a
  zone properly means a third column beside the two, which is a different shape from the one this package is built
  on.
* **`OffsetTime`** — there is no column to aim at. The offset is dropped outright on PostgreSQL, MySQL and DB2, and
  the column is inflated to a full timestamp on Oracle and SQL Server. A time of day with an offset and no date
  cannot resolve a daylight-saving rule in any case, which is why `TIME WITH TIME ZONE` is widely held to be a
  mistake in SQL itself.

Both fail quietly rather than loudly, which is why they are named here: an absent class is easier to explain than a
row which validated, persisted, and came back meaning something else.

`java.util.Date` and `Calendar` have no interval either. Jakarta Persistence still admits both, but only through
`@Temporal`, which is itself `@Deprecated(since = "3.2")` — and that annotation cannot reach the two attributes in
any case, since they are declared here and no `@AttributeOverride` carries it. Both types are also mutable, which a
value reached through two accessors and compared for order cannot survive.

## Using one

```java
@Access(AccessType.FIELD)                       // Hibernate infers this; EclipseLink requires it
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
s.setIntervalEnd(LocalDate.of(2026, 4, 1));

s.toString();                    // [2026-01-01, 2026-04-01)
s.isBounded();                   // true
s.isEmpty();                     // false
s.contains(LocalDate.of(2026, 4, 1));  // false — the end is exclusive
s.getTemporalAmount();           // P3M
s.lengthIn(ChronoUnit.DAYS);     // OptionalLong[90]
s.getIntervalEndInclusive();     // 2026-03-31
```

### Two intervals in one table

An entity extends the hierarchy and gets **one** interval, because a `@MappedSuperclass` is inherited once. A table
carrying two — a stay and a hold, an effective period and a billing period — needs the second form: an
`@Embeddable` of your own extending one of these classes, embedded as many times as wanted.

```java
@Embeddable
@Access(AccessType.FIELD)
public class DateInterval extends __MappedLocalDateInterval {
}
```

```java
@Entity
public class Booking {

    @Embedded
    @AttributeOverride(name = "intervalStart", column = @Column(name = "stay_start"))
    @AttributeOverride(name = "intervalEnd", column = @Column(name = "stay_end"))
    private DateInterval stay;

    @Embedded
    @AttributeOverride(name = "intervalStart", column = @Column(name = "hold_start"))
    @AttributeOverride(name = "intervalEnd", column = @Column(name = "hold_end"))
    private DateInterval hold;
}
```

That is what settles what the class may fix and what it may not. **The column names are defaults** — a downstream
with two intervals replaces both pairs, and `interval_start` is then never written to a schema at all. **The
attribute names are the opposite**: `intervalStart` and `intervalEnd` are declared on `___MappedTemporalInterval` and
cannot be renamed, so they are what an `@AttributeOverride`, a `@Convert(attributeName = …)` and every query path
must spell exactly. They are ordinary Java identifiers, visible on the accessors, and the static metamodel names them
type-safely.

### One class per point type, and not one per column shape

How a point is *stored* is a second axis — a native column, ISO text, a number — and a class per cell would be the
two axes multiplied. It is not needed, because the storage axis is reachable without a class: the two attributes are
declared on `___MappedTemporalInterval` and an entity reaches them by name, so
`@Convert(attributeName = "intervalStart", converter = …)` supplies a conversion and `@AttributeOverride` reshapes
the column, on the entity, in four lines. What a library can usefully hold is the converters, and those live in
[[Attribute Converters]] — one per type rather than one per pairing.

## What is not here

**There is no overlap and no adjacency between two intervals, anywhere.** Those are questions about a *pair of
rows*, and a pair of rows is the database's to compare.

**Containment is two questions wearing one name.** Finding the rows in effect at a moment is a *query* — the
predicate at the top of this page, against an ordinary index. Asking an interval already in hand whether it holds a
point is the *method*, and it is for the point which has not been to the database.

Two of the defaults compare, so they are only as good as the order the point type gives; `OffsetDateTime` is the one
shipped type whose order is not the timeline, and its class overrides both.

## Interval or range?

| | [[Temporal Intervals]] | [[Ordered Ranges]] |
| --- | --- | --- |
| Bound by | `Temporal & Comparable` — points on an axis | `Comparable` alone |
| Bounds | fixed `[start, end)` | per row, all nine shapes |
| Columns | two typed columns — a real `DATE` | two `VARCHAR` cuts |
| Length | a value, measured from the points | none — there is no axis |
| Database validates | yes | no |
| Admits | the `java.time` point types | `Duration`, `BigDecimal`, `Integer`, `String`, … |

**If the bound type is in fact uniform for a column, this package is the right one.** Two plain typed columns say it
better, keep a real `DATE`, measure their own length, and need no encoding at all.

## See also

* [[Ordered Ranges]] — the other half of the pair
* [[Attribute Converters]] — what supplies a `@Convert(attributeName = …)` here
* [[Colour Mapped Superclasses]] — the same `@MappedSuperclass` + forced `@Access(FIELD)` shape
* [[Known Limitations]]
