# Persistence Utils

**Artifact:** `io.github.jinahya:jinahya-persistence-utils`
**Packages:** `com.github.jinahya.persistence`, `com.github.jinahya.persistence.metamodel`
**Dependencies (all `provided`):** `jakarta.persistence-api`, `org.jspecify:jspecify`

Static helpers over the core Jakarta Persistence types. Every class is `final`, non-instantiable, and holds `static`
methods for a single specification type. Both packages are `@NullMarked`.

## `__EntityManagerUtils`

### Resource-level transactions

These drive a **resource-local** transaction, through `EntityManager.getTransaction()`. A container-managed JTA
entity manager rejects that call, with an `IllegalStateException`, before any of this can help.

Four shapes, each in a committing/rolling-back pair — the `rollback` flag, or the `…AndRollback` variant:

| Method | The callback |
| --- | --- |
| `getInTransaction(EntityManager, Supplier<R>, boolean rollback)` | `Supplier<R>` |
| `getInTransactionAndRollback(EntityManager, Supplier<R>)` | |
| `runInTransaction(EntityManager, Runnable, boolean rollback)` | `Runnable` |
| `runInTransactionAndRollback(EntityManager, Runnable)` | |
| `applyInTransaction(EntityManager, Function<EntityManager, R>, boolean rollback)` | the manager is handed to the function |
| `applyInTransactionAndRollback(EntityManager, Function<EntityManager, R>)` | |
| `acceptInTransaction(EntityManager, Consumer<EntityManager>, boolean rollback)` | the manager is handed to the consumer |
| `acceptInTransactionAndRollback(EntityManager, Consumer<EntityManager>)` | |

All of them throw `IllegalArgumentException` when the manager is already joined to a transaction.

**What the specification already covers, and what is added here.** Jakarta Persistence 3.2 has
`EntityManagerFactory.callInTransaction(Function)` and `runInTransaction(Consumer)` for the committing case on a
*factory*. What these add is the **rolling-back** case, which the specification has no equivalent of, and the same
shapes against an entity manager you already hold. The `…AndRollback` variants exist for tests: nothing the callback
does is persisted.

Exception behaviour is deliberate and documented in the source:

* Whatever the callback, the commit, or the rollback throws propagates **unchanged**, so a caller can still catch
  `OptimisticLockException` and friends by type.
* A failure while rolling back is attached to the original as a *suppressed* throwable rather than replacing it.
* The whole check-then-roll-back is guarded, not just the rollback — `EntityTransaction` permits `isActive()` itself
  to throw — and the rollback is conditional on `isActive()`, because a commit which failed has already rolled the
  transaction back and a second rollback would throw `IllegalStateException`.
* `begin()` runs *before* the guard, so a failure there is not cleaned up here.

The guard reads `isJoinedToTransaction()`, which the specification words for JTA. Both supported providers answer it,
for a resource-local entity manager, with exactly `getTransaction().isActive()` — so it is the same question, asked
in the one way that also answers correctly for a JTA entity manager which has been joined.

### The underlying JDBC `Connection`

| Method | What it does |
| --- | --- |
| `applyUnwrappedConnection(EntityManager, Function<Connection, R>)` | hands the connection to the function |
| `acceptUnwrappedConnection(EntityManager, Consumer<Connection>)` | the same, without a result |
| `applyUnwrappedConnectionInTransaction(…, boolean rollback)` | the same, inside a resource-level transaction |
| `applyUnwrappedConnectionInTransactionAndRollback(…)` | the same, always rolling back |
| `acceptUnwrappedConnectionInTransactionAndRollback(…)` | the consumer form of the above |

**These now delegate to `EntityManager.callWithConnection(ConnectionFunction)`, standard since Jakarta Persistence
3.2.** They used to call `manager.unwrap(Connection.class)` — which the specification never promised to answer — and
fall back, on failure, to a reflective dance through `org.hibernate.Session#doReturningWork`, which reported
EclipseLink's failures as Hibernate's and needed Hibernate to be resolvable from *this* class's loader. None of that
is left, and the module names no provider type anywhere.

Two things to know:

* **The function's own failure is handed back unchanged.** Both providers wrap whatever the function throws —
  Hibernate ORM in a bare `RuntimeException`, EclipseLink in a `PersistenceException` — and neither limits that to
  the checked exceptions the specification mentions. The throwable is captured as it leaves the function and
  rethrown here in place of the wrapper, so a caller can still catch its own failure by type.
* **The connection is only borrowed.** It is the provider's: the function must neither close it nor commit or roll
  back on it, and must not keep it beyond its own return. A manager not joined to a transaction is logged at
  `WARNING` and otherwise accepted — note that a provider is free to hand out no connection at all outside a
  transaction, and EclipseLink's `null` there is turned into a `PersistenceException` rather than being passed on.

## `__EntityManagerFactoryUtils`

| Method | Returns |
| --- | --- |
| `PersistenceUnitUtil getPersistenceUnitUtil(EntityManagerFactory)` | the factory's `PersistenceUnitUtil` |
| `<Y> Y getIdentifier(EntityManagerFactory, Object entity)` | the entity's id, cast to `Y`; `null` when it has none yet |
| `<Y> Y getVersion(EntityManagerFactory, Object entity)` | the entity's version; `null` when it has no version attribute, or none yet |
| `Metamodel getMetamodel(EntityManagerFactory)` | the factory's metamodel |

These used to memoize their results. The memoization was removed: a `PersistenceUnitUtil` holds its own factory, so a
`WeakHashMap` keyed by the factory could never expire, and both providers return an already-built instance from a
field anyway.

`__EntityManagerUtils.getIdentifier(EntityManager, Object)`, which carried `@Deprecated(forRemoval = true)`, is
**gone**. Use `__EntityManagerFactoryUtils.getIdentifier(EntityManagerFactory, Object)` with the manager's factory.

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
provider — picking a codec, say, or checking a value against the type which will hold it. `getJavaType()` is the
provider's view and providers disagree: for a `java.util.Date` field mapped as a timestamp, Hibernate ORM 7.4 and
EclipseLink report `java.util.Date`, while Hibernate ORM 7.2 reports `java.sql.Timestamp` — a type no value ever
actually held. The java member cannot drift that way.

`getAttributeValue` returns `@Nullable` because an attribute value simply is: an optional basic column, an unset
association, or a not-yet-assigned generated id all read back as `null`.

Writing through a property has three wrinkles the implementation handles:

* `Introspector` reports only `public` write methods, while Jakarta Persistence 3.2 §2.2 permits a `protected`
  property accessor. A declared-method scan up the hierarchy covers that before giving up.
* **A candidate is admitted by asking whether its *parameter* accepts the member type** — the only direction that
  means anything for a write method. This used to compare `getJavaType()` against the *read* type the other way
  round, so the provider disagreement above could make the introspected step reject the very setter it was looking
  for. The hierarchy scan runs two passes for the same reason: a setter whose parameter accepts the member type wins
  over any other single-argument setter of that name, so the choice does not depend on the unspecified order
  `getDeclaredMethods()` returns.
* The resolved setter is cached in a `ClassValue`, per runtime class, keyed by the **attribute name**. The class is
  part of the key because one `Attribute` of a `@MappedSuperclass` is shared by every subclass which inherits it, so
  caching by attribute alone let the first subclass written decide the write method for all of them. It is a
  `ClassValue` rather than a `static` map, and keyed by name rather than by the `Attribute` instance, so that nothing
  here outlives what it describes — an `Attribute` reaches its metamodel, and so the factory which built it, and a
  build which opens and closes a factory per test would otherwise accumulate one live persistence unit per entry.

### `__ManagedTypeUtils` and `__EntityTypeUtils`

Each lookup comes in a `find…` form returning an `Optional` and a `get…` form which throws, and in a single-factory
and an `Iterable`-of-factories form:

| Method | Result |
| --- | --- |
| `__ManagedTypeUtils.findManagedType(Class<X>, EntityManagerFactory)` | `Optional.empty()` when the factory does not manage the class |
| `__ManagedTypeUtils.findManagedType(Class<X>, Iterable<? extends EntityManagerFactory>)` | the first factory which knows it wins |
| `__ManagedTypeUtils.getManagedType(…)` | `IllegalArgumentException` instead of an empty optional |
| `__EntityTypeUtils.findEntityType(Class<X>, …)` / `getEntityType(Class<X>, …)` | the same, for a class mapped as an entity |
| `__EntityTypeUtils.getManagedType(…)` | delegates to `__ManagedTypeUtils` |

`Metamodel.managedType(Class)` *throws* for a class it does not manage — it never returns `null` — and turning that
into an answer a caller can branch on is what the `find…` methods are for.

**Neither memoizes**, on purpose: a cache keyed by the class alone would answer a later call from a *different* set
of factories with the first caller's factory, and, never being evicted, would pin the application's classes for the
life of the JVM. What it saved is a map lookup inside the provider's metamodel.
