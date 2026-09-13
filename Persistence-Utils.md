# Persistence Utils

**Artifact:** `io.github.jinahya:jinahya-persistence-utils`
**Packages:** `com.github.jinahya.persistence`, `com.github.jinahya.persistence.metamodel`
**Dependencies (all `provided`):** `jakarta.persistence-api`, `org.jspecify:jspecify`

Static helpers over the core Jakarta Persistence types. Every class is `final`, non-instantiable, and holds `static`
methods for a single specification type. Both packages are `@NullMarked`.

## `__EntityManagerUtils`

### Resource-level transactions

| Method | What it does |
| --- | --- |
| `getInTransaction(EntityManager, Supplier<R>, boolean rollback)` | begins a transaction, runs the supplier, then commits or rolls back |
| `getInTransactionAndRollback(EntityManager, Supplier<R>)` | same, always rolling back |
| `applyInTransaction(EntityManager, Function<EntityManager, R>, boolean rollback)` | the manager is handed to the function |
| `applyInTransactionAndRollback(EntityManager, Function<EntityManager, R>)` | same, always rolling back |

All four throw `IllegalArgumentException` when the manager is already joined to a transaction.

Exception behaviour is deliberate and documented in the source:

* Whatever the supplier, the commit, or the rollback throws propagates **unchanged**, so a caller can still catch
  `OptimisticLockException` and friends by type.
* A failure while rolling back is attached to the original as a *suppressed* throwable rather than replacing it.
* The rollback in the cleanup path is conditional on `isActive()`, because a commit that failed has already rolled
  the transaction back and a second rollback would throw `IllegalStateException`.
* `begin()` runs *before* the guard, so a failure there is not cleaned up here.

The `…AndRollback` variants exist for tests: nothing the supplier or function does is persisted.

### Unwrapping a JDBC `Connection`

| Method | What it does |
| --- | --- |
| `applyUnwrappedConnection(EntityManager, Function<Connection, R>)` | unwraps a `Connection` and applies the function |
| `applyUnwrappedConnectionInTransaction(…, boolean rollback)` | the same, inside a resource-level transaction |
| `applyUnwrappedConnectionInTransactionAndRollback(…)` | the same, always rolling back |

`applyUnwrappedConnection` first tries `manager.unwrap(Connection.class)`. If that fails, it falls back to a
reflective Hibernate route (`Session.doReturningWork(ReturningWork)`), resolved entirely with `Class.forName` so that
the module needs Hibernate neither at compile time nor at runtime. If both routes fail, a fresh `RuntimeException` is
thrown whose *cause* is the fallback failure and whose *suppressed* throwable is the original unwrap failure.

Two things to know:

* **Only the acquisition of the connection is guarded.** An exception thrown by the function on the primary route
  propagates unchanged; it is not misreported as an unwrap failure, and the function is not run twice.
* The connection is **not closed** by these methods, and a manager not joined to a transaction is logged at
  `WARNING` and otherwise accepted.

### Deprecated

`getIdentifier(EntityManager, Object)` is `@Deprecated(forRemoval = true)`. Use
`__EntityManagerFactoryUtils.getIdentifier(EntityManagerFactory, Object)` with the manager's factory.

## `__EntityManagerFactoryUtils`

| Method | Returns |
| --- | --- |
| `<Y> Y getIdentifier(EntityManagerFactory, Object entity)` | the entity's id, cast to `Y`; `null` when it has none yet |
| `Metamodel getMetamodel(EntityManagerFactory)` | the factory's metamodel |

Both used to memoize their results. The memoization was removed: a `PersistenceUnitUtil` holds its own factory, so a
`WeakHashMap` keyed by the factory could never expire, and both providers return an already-built instance from a
field anyway.

## `com.github.jinahya.persistence.metamodel`

### `__AttributeUtils`

An `Attribute` is mapped either to a `Method` or to a `Field`. These methods hide that distinction — they read
`Attribute.getJavaMember()`, make it accessible when required, and work with it reflectively.

| Method | Notes |
| --- | --- |
| `<R> R applyJavaMember(Attribute<?,?>, Function<Method, Function<Field, R>>)` | curried; exactly one of the two arguments is non-`null` |
| `Class<?> getJavaMemberType(Attribute<?,?>)` | the field's type, or the getter's return type |
| `<A extends Annotation> A getJavaMemberAnnotation(Attribute<?,?>, Class<A>)` | `null` when absent |
| `<Y> Y getAttributeValue(Object entity, Attribute<?, ? extends Y>)` | reads through the getter or the field |
| `<T> T setAttributeValue(Object entity, Attribute<?, ? extends T>, Object value)` | writes through the setter or the field |

**Prefer `getJavaMemberType` over `Attribute.getJavaType()`** wherever the answer has to mean the same thing on every
provider — picking a codec, say. `getJavaType()` is the provider's view and providers disagree: for a
`java.util.Date` field mapped as a timestamp, Hibernate ORM 7.4 and EclipseLink report `java.util.Date`, while
Hibernate ORM 7.2 reports `java.sql.Timestamp` — a type no value ever actually held. The java member cannot drift
that way.

Writing through a property has two wrinkles the implementation handles:

* `Introspector` reports only `public` write methods, while Jakarta Persistence 3.2 §2.2 permits a `protected`
  property accessor. A declared-method scan up the hierarchy covers that before giving up.
* The resolved setter is cached under a `(runtime class, attribute)` pair, **not** under the attribute alone. One
  `Attribute` of a `@MappedSuperclass` is shared by every subclass which inherits it, so caching by attribute alone
  let the first subclass written decide the write method for all of them.

### `__ManagedTypeUtils` and `__EntityTypeUtils`

| Method | Throws |
| --- | --- |
| `__ManagedTypeUtils.getManagedType(Class<X>, Iterable<? extends EntityManagerFactory>)` | `IllegalArgumentException` when no factory manages the class |
| `__EntityTypeUtils.getEntityType(Class<X>, Iterable<? extends EntityManagerFactory>)` | `IllegalArgumentException` when no factory maps the class as an entity |
| `__EntityTypeUtils.getManagedType(…)` | delegates to `__ManagedTypeUtils` |

Both look a type up across an `Iterable` of factories and take the first match. **Neither memoizes**, on purpose: a
cache keyed by the class alone would answer a later call from a *different* set of factories with the first caller's
factory, and, never being evicted, would pin the application's classes for the life of the JVM.

Note that `Metamodel.managedType(Class)` *throws* for a class it does not manage — it never returns `null` — so both
lookups catch `IllegalArgumentException` per factory and fall through to the next one.
