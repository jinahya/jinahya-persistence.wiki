# Self-Referencing Entities

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more`
**Types:** `__SelfReferencing<T>`, `__SelfReferencingOrdered<T>`, `@__SelfReferencingParent`,
`@__SelfReferencingOrdinal`, `__SelfReferencingUtils`, `__SelfReferencingOrderedUtils`,
`__SelfReferencingQueryUtils`, `__SelfReferencingOrderedQueryUtils`

Two interfaces for entities which reference other instances of their own type, two annotations which say where the
implementing entity keeps the values the interfaces themselves cannot hold, and four utility holders — two which read
those members, two which query with them.

> **Restructured in the working tree (`0.5.5-SNAPSHOT`).** Sibling ordering moved out of `__SelfReferencing` into
> `__SelfReferencingOrdered`, and `__SelfReferencingUtils.ordinalOf` moved with it. See
> [What changed](#what-changed-in-055) at the bottom.

## Two layers

`__SelfReferencing` describes a **rooted tree**: every instance has a parent and a depth, and the instances sharing a
parent form a **set**. `__SelfReferencingOrdered` describes an **ordered tree**, where those same instances form a
**sequence**.

That is strictly more structure, and nothing in the base interface implies it — an order among siblings is not a
detail of a hierarchy, it is something laid on top of one.

**Which is why it is a type rather than a value.** Whether a hierarchy orders its children is a property of the
*implementation type*, not of any one instance, so it is answered by `instanceof` rather than by a `null` every
caller has to remember to check. An entity which does not order its siblings implements `__SelfReferencing` and stops
there.

## `__SelfReferencing<T>`

```java
public interface __SelfReferencing<T extends __SelfReferencing<T>> {

    @Nullable
    T getHierarchyParent();

    @PositiveOrZero
    int getHierarchyDepth();
}
```

An instance exposes its position within the hierarchy: the instance it directly references as its parent, and how far
it sits from the root. A root instance has no parent and a depth of `0`; every other instance has a parent whose
depth is exactly one less than its own.

### It describes a view, not a mapping

These methods are **not** meant to be mapped, on their own, to persistent attributes. An implementing entity decides
how the relationship is actually stored — typically a self-referencing many-to-one association for the parent — and
how the depth is derived.

**That is a convention, not something the interface can enforce.** Jakarta Persistence reads mapping annotations from
the entity class and its `@MappedSuperclass`es; an implemented *interface* is not part of the mapping. So an
implementing entity which uses property access, and declares its own `getHierarchyDepth()`, has to annotate that
accessor `@Transient` itself. Annotating the methods here would do nothing for it, which is why they are not
annotated.

Jakarta Validation behaves differently: it *does* inherit constraint declarations from implemented interfaces, so the
`@PositiveOrZero` on `getHierarchyDepth()` genuinely constrains every implementation.

## `__SelfReferencingOrdered<T>`

```java
public interface __SelfReferencingOrdered<T extends __SelfReferencingOrdered<T>> extends __SelfReferencing<T> {

    @Nullable @NotNull @PositiveOrZero @Transient
    default Integer getSiblingOrdinal() {          // reads the @__SelfReferencingOrdinal member
        return __SelfReferencingOrderedUtils.ordinalOf((T) this);
    }
}
```

Splitting the layer off splits the **two absences** which a single nullable ordinal used to run together, and hands
each to whatever can actually see it:

| Absence | Now settled by |
| --- | --- |
| this hierarchy has no order | which interface the entity implements — a fact about the *type* |
| this instance has not been *given* its ordinal | `@NotNull`, like any unset column — a fact about the *state* |

Neither is a `null` the caller has to interpret.

Which is also why the ordinal stays an `Integer` rather than becoming a primitive. An `int` cannot be unassigned: it
reads `0`, the head of the sibling group, and an entity which simply forgot to place an instance jumps it in front of
every sibling which was placed on purpose. An `Integer` reads `null`, and the constraint names the property before
the insert.

### What it promises, and what it does not

It promises that every instance carries a sort key, and that the keys of two **siblings** may be compared. It does
**not** promise those keys are distinct: two siblings can both answer `3`, and no type can stop them. Where ties must
not happen, say so in the schema — a unique constraint over the parent reference and the ordinal — and order by a
tiebreak such as the identifier anyway.

Nor does it promise anything about *how* the numbers are maintained. Dense numbering which renumbers a group on
insert, sparse numbering which leaves gaps to insert into, who assigns the value of a newly persisted instance — all
of that is the entity's policy, and the interface neither asks nor answers.

### Two traps worth knowing

**The ordinal belongs to the relationship, not to the instance.** It says where an instance sits among the children
of one particular parent, which is why it lives in the same row as the reference to that parent — and why moving an
instance to another parent leaves it meaningless. Reparenting and reassigning the ordinal are one operation, not
two.

**The value is not globally comparable.** Sorting a flat query result by `getSiblingOrdinal()` compiles, looks right,
and interleaves instances from unrelated parents. Comparisons are valid within a sibling group; ordering a whole tree
means comparing the sequence of ordinals from the root down, not the single value found here.

### One thing not to do in an override

Jakarta Validation evaluates `@NotNull` and `@PositiveOrZero` by **calling** the method. An override which throws for
an instance it considers incomplete does not produce a violation; it aborts the validation pass, and Hibernate
Validator reports `HV000090: Unable to access getSiblingOrdinal` with nothing else said. Answer with what is there
and let the constraints judge it.

Note also that `@PositiveOrZero` says only that no ordinal is negative. It does not say that some sibling holds `0`:
a group numbered `5, 9, 12` satisfies it. "`0` is the first sibling" describes numbering anchored at zero, which is
the reading intended here but is the entity's to keep.

## Marking the members

An interface holds no state, so the association lives on the entity. The two annotations say which member it is,
taking the place of a name convention — which would break, silently, the moment the member is renamed.

```java
@Entity
public class Category implements __SelfReferencingOrdered<Category> {

    @__SelfReferencingParent
    @ManyToOne(fetch = FetchType.LAZY, optional = true)
    @JoinColumn(name = "hierarchy_parent_id", nullable = true, insertable = true, updatable = false)
    private Category parent;

    @__SelfReferencingOrdinal
    @NotNull
    @PositiveOrZero
    @Column(name = "sibling_ordinal", nullable = false, insertable = true, updatable = true)
    private Integer siblingOrdinal;

    @Nullable
    @Transient
    @Override
    public Category getHierarchyParent() {
        return __SelfReferencingUtils.parentOf(this);
    }
}
```

| | `@__SelfReferencingParent` | `@__SelfReferencingOrdinal` |
| --- | --- | --- |
| Required | yes, on every `__SelfReferencing` | yes, on every `__SelfReferencingOrdered` |
| Member type | the entity's own type | `int` or `Integer` — **prefer `Integer`** |
| Where | `FIELD` or `METHOD` | `FIELD` or `METHOD` |
| Retention | `RUNTIME` — the member is looked up while the application runs | the same |

**Both marks are now required of the types which carry them.** Ordering is declared by implementing
`__SelfReferencingOrdered`, not by whether the ordinal mark happens to be present, so a missing mark on a type which
reaches the lookup is a broken implementation and fails. An entity which does not order its siblings implements
`__SelfReferencing` alone and never writes `@__SelfReferencingOrdinal` at all.

**This is the back door, not the front one.** An entity which names its member so that its own accessor already comes
out as `getHierarchyParent()` — written by hand or generated — satisfies the interface directly and never goes near
reflection. The mark is still worth carrying then: it is what says where the association lives.

### `int` or `Integer`

Both are read, and the choice decides what a forgotten assignment looks like. An `Integer` constrained `@NotNull`
fails validation before the insert. An `int` cannot fail: it reads `0`, which is the *head* of the sibling group, so
the instance silently jumps ahead of every sibling which was placed on purpose.

Prefer the `Integer`, and give a newly persisted instance an ordinal past the end of its group rather than leaning on
a default. It also lines up with `getSiblingOrdinal()`, which answers an `Integer` too, so an entity implementing
that method by returning the member has nothing to unbox and no `NullPointerException` to throw from inside its own
accessor.

### Where the mark goes, and why it matters

It goes on whichever member the entity's own access type maps the value on — the **field** under `FIELD` access, the
**accessor** under `PROPERTY` access. Access type is the entity's to choose — for the whole entity or for a single
attribute, with `@Access` — and this library neither imposes one nor has any way to see which one was chosen, so both
placements are accepted.

Marking a field *and* its own accessor is allowed, and **the accessor wins**. That is the one behavioural difference
between the two placements: reading a marked field does not go through the accessor a provider generates, hence does
not trigger the initialization which would fetch the parent — an **uninitialized proxy answers `null`**, as a value
rather than as an exception, indistinguishable from a root. A marked accessor is invoked, and does not have that
problem.

A marked accessor has to take no arguments and return a value — `int` or `Integer` for the ordinal; anything else
fails the lookup.

Two things not to do:

* **Do not add `@Column` to the marked parent member.** Hibernate rejects it while building the mapping —
  `AnnotationException: … is a '@ManyToOne' association and may not use '@Column' …`, a failure to start rather than
  an annotation quietly ignored. Use `@JoinColumn`.
* **Do not omit `@Transient`** on a derived accessor under `PROPERTY` access. A declared accessor is a mapping
  candidate; a mark neither makes it one nor keeps it from becoming one, and nothing declared on the interfaces
  supplies it. Omit it and the entity gains a column it never asked for.

An ordinal need not be stored at all — an entity which *derives* it has no field to mark, and marks the accessor
which computes it:

```java
@__SelfReferencingOrdinal
@Transient
public int getDisplayOrder() {
    return siblings().indexOf(this);
}
```

What counts as the siblings of a root — the instances with no parent, or nothing at all — is the entity's to settle
there; the mark says only where the answer is read from.

## Reading the marked members

| Holder | Method | Result |
| --- | --- | --- |
| `__SelfReferencingUtils` | `<T> T parentOf(T instance)` | the value of the `@__SelfReferencingParent` member; `null` when the instance is a root |
| `__SelfReferencingOrderedUtils` | `<T> Integer ordinalOf(T instance)` | the value of the `@__SelfReferencingOrdinal` member |

The split is the split the interfaces make, carried through: `ordinalOf` is bounded by `__SelfReferencingOrdered`, so
a hierarchy without an order is turned away **by the compiler** rather than by a `null`.

Both throw `IllegalStateException` when the class tree carries **no** such member or more than one; `ordinalOf` also
when the marked member is typed neither `int` nor `Integer`. An annotated method which is not an accessor — one
taking arguments, or returning `void` — fails the lookup the same way.

### How the lookup behaves

* The scan starts at the instance's **runtime** class — which may well be a provider's proxy subclass — and stops at,
  but does not include, `Object`. Fields and methods are scanned alike, because the access type belongs to the
  annotated class and is not visible from here.
* Because it starts at the most derived type, an annotated method is seen before the method it overrides, and the
  ones above it are skipped by name; bridge and synthetic members are skipped for the same reason. A class which
  annotates an accessor and a subclass which annotates its override are therefore **one** mark, not two.
* Each result is cached in a `ClassValue`, computed once per type and safe to share between threads, so that walking
  a hierarchy — which calls back for every step — does not rescan a class tree on every read. A `ClassValue` also
  ties each entry to the class it was computed from, so a redeployed application does not leak its class loader.

The caches live in the utility holders rather than on the interfaces because a field of an interface is
`public static final` with no way to say otherwise: a cache declared there would be inherited by every implementing
type, reachable as `Category.PARENT_MEMBERS`, and would stand in the published contract next to the constants meant
to be read. An interface can hide a method; it cannot hide a field.

The mechanical half — finding a member an annotation points at, asking what type it holds, reading it, and asking the
metamodel which attribute maps it — lives in the package-private `___Utils`, with nothing of any mark's own meaning.
The rules which say whether a mark is required, and which type it has to hold, belong to whoever owns the mark.

## Querying a hierarchy

`__SelfReferencingQueryUtils` and `__SelfReferencingOrderedQueryUtils` select with portable criteria queries. What
makes them worth having is not the SQL, which is ordinary, but **where the column names come from**: a
self-referencing entity stores its parent in a member named on its own terms, so a query written by hand has to agree
on that name and breaks, silently, the day it changes. These read the mark and ask the metamodel which attribute maps
it.

```java
// a plain hierarchy: the ordering is the caller's, because a hierarchy has none
final var byName = (BiFunction<CriteriaBuilder, Root<Category>, List<Order>>)
        (b, r) -> List.of(b.asc(r.get("name")));

final List<Category> roots = __SelfReferencingQueryUtils.selectRoots(
        entityManager, Category.class, byName, Stream::toList
);

// an ordered hierarchy: there is nothing to pass
final List<Category> inOrder =
        __SelfReferencingOrderedQueryUtils.selectRoots(entityManager, Category.class, Stream::toList);
```

A root is an instance whose parent reference holds no value, so this is **one query and no walk**.

The roots of a hierarchy are siblings of one another — each of them has no parent, so they share one — which is why
the sibling ordinal is what orders them, rather than being a thing that only applies further down. The ordered form
orders by the ordinal and then by the **identifier**, as a tiebreak: nothing makes the ordinals of a sibling group
distinct, so without one, two roots sharing an ordinal come back in whichever order the database felt like, and not
necessarily the same one twice running. A composite identifier has no single term to order by and simply goes
without.

### Why the result is a function and not a list

The stream lives no longer than the call: it is handed to the `mapping` and is spent when that returns, which is what
lets a provider hold a cursor open for it and close it afterwards. Answering with the stream itself would leave that
to the caller and to no-one in particular, which is why there is no overload which does — whatever shape the roots
are wanted in is said in the `mapping`:

```java
final long count = __SelfReferencingQueryUtils.selectRoots(
        entityManager, Category.class, byName, Stream::count);

final Optional<Category> first = __SelfReferencingOrderedQueryUtils.selectRoots(
        entityManager, Category.class, Stream::findFirst);
```

Note that the result type is inferred from what the call is assigned to, and a method which is overloaded on its
parameter — AssertJ's `assertThat` being the one to trip over — gives the compiler nothing to infer from. A local
variable settles it. The ordering, likewise, is a *function* rather than a list of `Order`s because an order belongs
to the root it was built from, and the root of the query is made inside.

Both throw `IllegalArgumentException` when the entity class is not an entity of the manager's persistence unit, and
`IllegalStateException` for the mark problems above — plus the case where the marked member is real but **no
persistent attribute maps it**.

## What changed in `0.5.5`

| Before | Now |
| --- | --- |
| `__SelfReferencing.getSiblingOrdinal()` | `__SelfReferencingOrdered.getSiblingOrdinal()` |
| `__SelfReferencingUtils.ordinalOf(…)` | `__SelfReferencingOrderedUtils.ordinalOf(…)` |
| `@__SelfReferencingOrdinal` optional; `ordinalOf` answered `null` without it | required of an `__SelfReferencingOrdered` type; a missing mark fails |
| ordinal typed `Integer` only | `int` or `Integer`, with `Integer` preferred for the reason above |
| `null` meant "this type does not order its siblings" | the type does; `null` now means "not assigned yet", and `@NotNull` reports it |

An entity which ordered its siblings changes one word — `implements __SelfReferencing<Category>` becomes
`implements __SelfReferencingOrdered<Category>` — and any call to `__SelfReferencingUtils.ordinalOf` moves to
`__SelfReferencingOrderedUtils`. An entity which did not order them changes nothing.

`__SelfReferencingConstants.MIN_DEPTH` and `__SelfReferencingOrdinalConstants.MIN_ORDINAL` are new holders carrying
the two minimums, both `0`. Nothing in the library reads them yet — the constraints are still written
`@PositiveOrZero` — so treat them as names to refer to rather than as something already wired in.

## See also

* [[Naming Conventions]] — why every type here is prefixed
* [[Known Limitations]]
