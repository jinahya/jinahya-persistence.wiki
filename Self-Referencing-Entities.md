# Self-Referencing Entities

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Type:** `com.github.jinahya.persistence.more.__SelfReferencing<T>`

An interface for entities which reference other instances of their own type, forming a hierarchy.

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

## It describes a view, not a mapping

These methods are **not** meant to be mapped, on their own, to persistent attributes. An implementing entity decides
how the relationship is actually stored — typically a self-referencing many-to-one association for the parent — and
how the depth is derived.

**That is a convention, not something this interface can enforce.** Jakarta Persistence reads mapping annotations
from the entity class and its `@MappedSuperclass`es; an implemented *interface* is not part of the mapping. So an
implementing entity which uses property access, and declares its own `getHierarchyDepth()`, has to annotate that
accessor `@Transient` itself. Annotating the methods here would do nothing for it, which is why they are not
annotated.

## Jakarta Validation behaves differently

Validation *does* inherit constraint declarations from implemented interfaces, so the `@PositiveOrZero` on
`getHierarchyDepth()` genuinely constrains every implementation.
