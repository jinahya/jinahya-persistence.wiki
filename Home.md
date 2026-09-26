# jinahya-persistence

`jinahya-persistence` is a small multi-module toolkit that complements **Jakarta Persistence 3.2**. It does not wrap
the specification, replace a provider, or introduce a repository abstraction. Each module adds one narrow thing that
Jakarta Persistence leaves to the application: transaction and metamodel helpers, mapping building blocks (attribute
converters, stable enum discriminators, self-referencing hierarchies, colour mapped superclasses), application-level
attribute encryption, and test-support base classes.

Everything is written against the specification API only. No module has a compile-time or runtime dependency on
Hibernate ORM or EclipseLink; the build exercises both.

> **This wiki documents the working tree (`0.5.5-SNAPSHOT`), not the latest release.** The published `0.5.4`
> artifacts are a different shape — see [Published artifacts](#published-artifacts).

## Project snapshot

| Item | Value |
| --- | --- |
| Maven coordinates (aggregator) | `io.github.jinahya:jinahya-persistence` (`pom`) |
| Latest release | `0.5.4` |
| Current source version | `0.5.5-SNAPSHOT` |
| Base package | `com.github.jinahya.persistence` |
| Java main source/target/release | `21` |
| Java test source/target/release | `25` |
| Build JDK requirement | JDK `25` (CI uses Temurin 25) |
| Parent POM | `io.github.jinahya:jinahya-parent:1.0.9` |
| Platform | Jakarta EE 11 (`jakarta.platform:jakarta.jakartaee-bom:11.0.0`) |
| License | Apache License 2.0 |

## Modules

| Module | Package | What it is for |
| --- | --- | --- |
| [[Persistence Utils]] (`jinahya-persistence-utils`) | `com.github.jinahya.persistence`, `….metamodel` | Resource-level transaction wrappers, the underlying JDBC `Connection`, reflective read/write of a metamodel `Attribute` |
| [[Attribute Converters]] (`jinahya-persistence-more`) | `com.github.jinahya.persistence.more.converter` | Converter contracts on two axes, plus ready-made converters for numbers, `java.time` values, `Y`/`N` flags and joined lists |
| [[Attribute Enums]] (`jinahya-persistence-more`) | `com.github.jinahya.persistence.more` | Enums whose persisted value is independent of `name()` and `ordinal()` |
| [[Self-Referencing Entities]] (`jinahya-persistence-more`) | `com.github.jinahya.persistence.more` | The view of an entity's position within a hierarchy of its own type, ordered or not |
| [[Colour Mapped Superclasses]] (`jinahya-persistence-more`) | `com.github.jinahya.persistence.more.colormodel` | CSS Color 4 / 5 colour models as `@MappedSuperclass`es |
| [[Temporal Intervals]] (`jinahya-persistence-more`) | `….more.temporalinterval` | `[start, end)` on a temporal axis, one class per `java.time` point type, each measuring its own length |
| [[Ordered Ranges]] (`jinahya-persistence-more`) | `….more.orderedrange` | A range over anything `Comparable`, carrying the open/closed bound of each end as data |
| [[Attribute Encryption]] (`jinahya-persistence-crypto`) | `com.github.jinahya.persistence.crypto` | Encrypting selected entity attributes at rest, through entity callbacks |
| [[Test Support]] (`jinahya-persistence-test-utils`, `jinahya-persistence-more-test`) | `….test.util`, `….more.test` | Randomizer / instantiator / persister SPIs, and abstract JUnit bases for converters and attribute enums |

`coverage-report-aggregated` is a build-only module; it aggregates every module's JaCoCo data and is not an artifact
anyone depends on.

Only `jinahya-persistence-crypto` depends on another module in the reactor (`-utils`, at `compile`);
`-more-test` depends on `-more` at `provided`. Everything else is independent.

### Published artifacts

| Artifact | On Central | Note |
| --- | --- | --- |
| `io.github.jinahya:jinahya-persistence-utils` | `0.5.4` | released as `JinahyaEntityManagerUtils` &c.; the `__`-prefixed API described here is unreleased |
| `io.github.jinahya:jinahya-persistence-more` | `0.5.4` | released without the `converter`, `temporalinterval`, `orderedrange`, `colormodel` (beyond RGB/RGBA, and under its old name `color`) and self-referencing work described here |
| `io.github.jinahya:jinahya-persistence-crypto` | `0.5.4` | |
| `io.github.jinahya:jinahya-persistence-more-test` | `0.5.4` | |
| `io.github.jinahya:jinahya-persistence-test-utils` | not published | new since `0.5.4` |

`jinahya-persistence-mapped` and `jinahya-persistence-mapped-test` were published up to `0.5.4` and **no longer
exist**; so do the JSON converters and the `more.entity_relationships` and `more.location` packages. Nothing in this
wiki describes them.

Three changes within the working tree need a call site edited:

* the converter package moved — see [Upgrading to 0.5.5](Attribute-Converters#upgrading-to-055);
* sibling ordering left `__SelfReferencing` for `__SelfReferencingOrdered` — see
  [What changed](Self-Referencing-Entities#what-changed-in-055);
* `more.color` was renamed `more.colormodel`, which is an import to edit and nothing more: every class in it keeps
  its name, its columns and its behaviour.

`more.temporalinterval` and `more.orderedrange` are wholly new; they were briefly named `more.interval` and
`more.range` before being renamed for what bounds them.

## Dependency shape

Two properties hold across the whole reactor and are worth relying on:

* **`compile` scope appears exactly once** — `-crypto` on `-utils`. Every other dependency of every module is
  `provided`, so adding one of these artifacts to a project pulls in nothing the project did not ask for.
* **Nothing is `runtime`-scoped.** Where a runtime implementation is needed — a persistence provider, a validation
  provider, a JDBC driver — the module leaves the choice to the consumer.

Every `jakarta.*` version comes from the Jakarta EE umbrella BOM and is therefore absent from the POMs. See
[[Build and Profiles]].

## Installation

```xml
<dependency>
  <groupId>io.github.jinahya</groupId>
  <artifactId>jinahya-persistence-more</artifactId>
  <version><!-- released version --></version>
</dependency>
```

Depend on the individual module you need; the aggregator is a `pom` and is not meant to be imported. Because the
modules' own dependencies are `provided`, your project supplies `jakarta.persistence-api`,
`jakarta.validation-api`, and a provider itself.

## Where to go next

* [[Getting Started]] — the shortest useful example from each module
* [[Build and Profiles]] — Jakarta EE alignment, the profile axes, and how to build against both providers
* [[Naming Conventions]] — what the leading underscores in the type names mean
* [[Known Limitations]] — what each module deliberately does not do

---

*This wiki documents the working tree of the `jinahya-persistence` repository. Where a statement is version-sensitive
it names the version it was written against.*
