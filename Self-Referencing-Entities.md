# Self-Referencing Entities

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more`
**Types:** `__SelfReferencing<T>`, `@__SelfReferencingParent`, `@__SelfReferencingOrdinal`, `__SelfReferencingUtils`

An interface for entities which reference other instances of their own type, forming a hierarchy, and two annotations
which say where the implementing entity keeps the values the interface itself cannot hold.

## `__SelfReferencing<T>`

```java
public interface __SelfReferencing<T extends __SelfReferencing<T>> {

    @Nullable
    T getHierarchyParent();

    @PositiveOrZero
    int getHierarchyDepth();

    @Nullable @PositiveOrZero @Transient
    default Integer getSiblingOrdinal() {         // reads the @__SelfReferencingOrdinal member
        return __SelfReferencingUtils.ordinalOf((T) this);
    }
}
```

An instance exposes its position within the hierarchy: the instance it directly references as its parent, how far it
sits from the root, and — optionally — where it sits among its siblings. A root instance has no parent and a depth of
`0`; every other instance has a parent whose depth is exactly one less than its own.

`getSiblingOrdinal()` returns `null` for a type which does not order its siblings, which is why it is `Integer` and
not `int`: the absence of an ordering and the first position among siblings are two different answers, and `0` cannot
carry both.

## It describes a view, not a mapping

These methods are **not** meant to be mapped, on their own, to persistent attributes. An implementing entity decides
how the relationship is actually stored — typically a self-referencing many-to-one association for the parent — and
how the depth is derived.

**That is a convention, not something this interface can enforce.** Jakarta Persistence reads mapping annotations
from the entity class and its `@MappedSuperclass`es; an implemented *interface* is not part of the mapping. So an
implementing entity which uses property access, and declares its own `getHierarchyDepth()`, has to annotate that
accessor `@Transient` itself. Annotating the methods here would do nothing for it, which is why they are not
annotated — and why the `@Transient` on `getSiblingOrdinal()` does not reach an implementation's own accessor either.

Jakarta Validation behaves differently: it *does* inherit constraint declarations from implemented interfaces, so the
`@PositiveOrZero` on `getHierarchyDepth()` genuinely constrains every implementation.

## Marking the members

An interface holds no state, so the association lives on the entity. The two annotations say which member it is,
taking the place of a name convention — which would break, silently, the moment the member is renamed.

```java
@Entity
public class Category implements __SelfReferencing<Category> {

    @__SelfReferencingParent
    @ManyToOne(fetch = FetchType.LAZY, optional = true)
    @JoinColumn(name = "hierarchy_parent_id", nullable = true, insertable = true, updatable = false)
    private Category parent;

    @__SelfReferencingOrdinal
    @Column(name = "sibling_ordinal", nullable = true)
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
| Required | yes, for `parentOf` | no — `ordinalOf` answers `null` for a type without it |
| Member type | the entity's own type | `Integer` (not `int`) |
| Where | `FIELD` or `METHOD` | `FIELD` or `METHOD` |
| Retention | `RUNTIME` — the member is looked up while the application runs | the same |

**This is the back door, not the front one.** An entity which names its member so that its own accessor already comes
out as `getHierarchyParent()` — written by hand or generated — satisfies the interface directly and never goes near
reflection. The mark is still worth carrying then: it is what says where the association lives.

### Where the mark goes, and why it matters

It goes on whichever member the entity's own access type maps the value on — the **field** under `FIELD` access, the
**accessor** under `PROPERTY` access. Access type is the entity's to choose, and this library neither imposes one nor
has any way to see which one was chosen, so both placements are accepted.

Marking a field *and* its own accessor is allowed, and **the accessor wins**. That is the one behavioural difference
between the two placements: reading a marked field does not go through the accessor a provider generates, hence does
not trigger the initialization which would fetch the parent — an **uninitialized proxy answers `null`**, as a value
rather than as an exception, indistinguishable from a root. A marked accessor is invoked, and does not have that
problem.

Two things not to do:

* **Do not add `@Column` to the marked parent member.** Hibernate rejects it while building the mapping.
* **Do not omit `@Transient`** on a derived accessor under `PROPERTY` access. A declared accessor is a mapping
  candidate; this mark neither makes it one nor keeps it from becoming one, and nothing declared on
  `__SelfReferencing` supplies it. Omit it and the entity gains a column it never asked for.

An ordinal need not be stored at all — an entity which *derives* it has no field to mark, and marks the accessor
which computes it.

## `__SelfReferencingUtils`

| Method | Result |
| --- | --- |
| `<T> T parentOf(T instance)` | the value of the `@__SelfReferencingParent` member; `null` when the instance is a root |
| `<T> Integer ordinalOf(T instance)` | the value of the `@__SelfReferencingOrdinal` member; `null` when the type carries no such member |

`parentOf` throws `IllegalStateException` when the class tree carries **no** such member, or more than one;
`ordinalOf` only when there is more than one, or when the marked member is not typed `Integer`. An annotated method
which is not an accessor — one taking arguments, or returning `void` — fails the lookup the same way.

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

The caches live here rather than on `__SelfReferencing` because a field of an interface is `public static final` with
no way to say otherwise: a cache declared there would be inherited by every implementing type, reachable as
`Category.PARENT_MEMBERS`, and would stand in the published contract next to the constants meant to be read. An
interface can hide a method; it cannot hide a field.
