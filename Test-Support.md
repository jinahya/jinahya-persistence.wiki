# Test Support

Two modules exist purely to be extended from another project's tests. Both put their helper types in **`src/main`**,
not `src/test`, so that they can be depended on normally.

| Module | Package | Subject |
| --- | --- | --- |
| `jinahya-persistence-test-utils` | `com.github.jinahya.persistence.test.util` | building entity instances: instantiate → randomize → persist |
| `jinahya-persistence-more-test` | `com.github.jinahya.persistence.more.test` | testing what `-more` defines: attribute converters and attribute enums |

Because the helpers live in `src/main`, the scope of a testing library becomes a published-API decision:

* `-more-test` needs `junit-jupiter-api` at compile time and cannot avoid it — its base classes carry the `@Test`
  methods a subclass inherits, and implement JUnit extension interfaces in their own signatures. It is `provided`,
  so a consumer's JUnit version wins.
* Nothing else is needed. AssertJ, Mockito and `junit-platform-commons` were each removed in favour of what
  `org.junit.jupiter.api.Assertions` and plain reflection already provide.
* `-test-utils` needs no testing library at all in `src/main`; the randomization engines are its subject matter, and
  all are `provided`.

`jinahya-persistence-test-utils` is **not published to Maven Central**; it does not exist in the released `0.5.4`
at all. `jinahya-persistence-more-test` is published, but the `0.5.4` release predates the converter package these
bases are now typed against.

---

# `jinahya-persistence-test-utils`

## The three roles

| Role | Abstraction | Required | When none is located |
| --- | --- | --- | --- |
| create an instance | `__Instantiator<T>` | no | the target's no-argument constructor is used (it may be `private`) |
| fill it with data | `__Randomizer<T>` | yes, to persist | `newRandomizedInstanceOf` returns empty |
| persist it | `__Persister<T>` | yes, to persist | `newPersistedInstanceOf` throws |

Each role has a `__XxxUtils` class which locates it by convention and applies it:
`__InstantiatorUtils.newInstantiatedInstanceOf(Class)`, `__RandomizerUtils.newRandomizedInstanceOf(Class)`,
`__PersisterUtils.newPersistedInstanceOf(EntityManager, Class)`.

Declare an `__Instantiator` for a class which has no no-argument constructor, or which needs constructor arguments to
be usable. Override `__Persister` for an entity whose required associations have to be persisted first.

## The convention

For a target class `Foo`, `locateStandard` probes, in order:

1. `FooRandomizer` — declared beside `Foo`
2. `Foo_Randomizer` — declared beside `Foo`

and likewise for `Instantiator` and `Persister`. That is the whole rule, and it is identical for all three roles.

A counterpart is always a **sibling** of its target class. One nested inside the target is not probed — it would have
to be declared in the target's own source, which the ordinary `main`/`test` split cannot do — and the enclosing class
of a nested target is not consulted either. **A class nested inside another, such as an `@Embeddable` identifier
declared inside its entity, has to be declared as a top-level class to have a counterpart of its own.**

The convention spans source sets: an entity in `src/main/java/com/foo/Foo.java` and its `FooRandomizer` in
`src/test/java/com/foo/` are the same package, and both are on the test classpath.

Every located class is instantiated reflectively and must declare an accessible no-argument constructor. A class the
convention cannot reach — a local or an anonymous class — has no helper.

## Usage

```java
class FooRandomizer extends __Randomizer.___OfEasyRandom<Foo> {
    FooRandomizer() {
        super(Foo.class, List.of("id"));   // leave the generated identifier alone
    }
}

class FooPersister extends __Persister<Foo> {
    FooPersister() {
        super(Foo.class);
    }
}
```

```java
final var foo = __PersisterUtils.newPersistedInstanceOf(entityManager, Foo.class);
```

The instance is persisted but **not flushed**.

Fields named in `excludedFields` are left at whatever value the instance already carries — which is how a generated
identifier, a version, or an auditing column is kept out of the way of the provider.
`__RandomizerUtils.moreExcludedFields(Iterable, …)` composes exclusion lists.

## Randomizer flavors

| Flavor | Engine | Instantiation | Needs accessors | Jakarta constraints |
| --- | --- | --- | --- | --- |
| `___OfPodam` | [PODAM](https://mtedone.github.io/podam/) | populates an instance from the located instantiator | **yes** | honored |
| `___OfInstancio` | [Instancio](https://www.instancio.org) | fills an instance from the located instantiator | no | opt-in |
| `___OfEasyRandom` | [Easy Random](https://github.com/j-easy/easy-random) | constructs the instance itself, bypassing constructors | no | unsupported |
| `___OfFixtureMonkey` | [Fixture Monkey](https://naver.github.io/fixture-monkey) | constructs the instance itself, through its no-arg constructor | no | opt-in, via plugin |

Only `___OfPodam` and `___OfInstancio` use the located `__Instantiator`.

**`___OfPodam`** reads `jakarta.validation.constraints` with no further setup — and is the only flavor which needs
the target class to expose getters and setters. PODAM writes a property through its setter and recurses into one
through its getter; it never assigns a field reflectively. **A JPA entity mapped with field access is left entirely
unpopulated, silently and without an error.** Constraint support is also partial and keyed to the *field*: verified
against PODAM 8.0.2, `@Size`, `@Email`, `@Past` and a `@Min`/`@Max` pair are honored, while a lone `@Max` is ignored
and `@Pattern` yields `null`. Do not take a randomized instance to be a valid one without validating it.

**`___OfInstancio`** is the flavor for a field-access entity when the located `__Instantiator` still has to decide
how the instance is constructed: it fills the instance it is handed, through Instancio's existing-object API (still
marked experimental). Only a `null` field, and a primitive still at its default, is filled, so a value a constructor
assigned survives even when it is not excluded. Override `getInstancioSettings()` for `Keys.BEAN_VALIDATION_ENABLED`
and `Keys.JPA_ENABLED`; override `getInstancio(instance)` for selectors or a replay seed.

**`___OfEasyRandom`** bypasses constructors entirely and honors no constraint at all: Easy Random 6 removed its
constraint support outright — the `easy-random-bean-validation` artifact, which bound the `javax` annotations and so
honored nothing on this platform anyway, is gone. Override `getSeed()`, `getEasyRandomParameters()` or
`getEasyRandom()` to configure it.

**`___OfFixtureMonkey`** writes fields reflectively too, but goes through a no-argument constructor, which it
requires, so a value that constructor assigns is in place before the fields are written and an excluded field keeps
it. It is the flavor whose builder a subclass can drive property by property, by overriding `getArbitraryBuilder()`;
override `getFixtureMonkey()` to configure the engine — keeping the exclusion configuration if you replace it — or to
register the `JakartaValidationPlugin` from `com.navercorp.fixturemonkey:fixture-monkey-jakarta-validation`.

Every engine is `provided`, so a consumer brings only the one it uses: `uk.co.jemos.podam:podam`,
`org.instancio:instancio-core`, `org.jeasy:easy-random`, or `com.navercorp.fixturemonkey:fixture-monkey`.

> No flavor promises that a randomized instance satisfies every persistence constraint. Assert on what matters.

You can also extend `__Randomizer` directly and implement `get()` to populate instances by hand;
`newTargetInstance()` gives you the instantiator-produced instance.

---

# `jinahya-persistence-more-test`

## Attribute converters

`__AttributeConverter_Test<C extends AttributeConverter<X, Y>, X, Y>` is the base for testing any attribute
converter. A subclass names the converter and the two types it converts between, and each assertion takes an
`__AttributeConverterTestCase<X, Y>`, which pairs an entity attribute with the db data it should become.

```java
__AttributeConverterTestCase.of(attribute, dbData)
```

The two assertions —
`convertToDatabaseColumn_ResultEqualsToExpectedDbData_GivenAttribute(testCase)` and
`convertToEntityAttribute_ResultEqualsToExpectedAttribute_GivenDbData(testCase)` — are `protected` and, as of the
working tree, **carry no `@TestTemplate`**: a subclass calls them from its own `@Test` or `@ParameterizedTest`
methods. The invocation-context providers
(`__ConvertToDatabaseColumnTestInvocationContextProvider` / `__ConvertToEntityAttributeTestInvocationContextProvider`)
are still there, and a subclass which registers one drives those methods as templates instead; nothing here registers
one for you.

Specializations for the `String`-valued converters, both typed against the `…more.converter` interfaces:

* `__StringAttributeConverter_Test<C extends __StringAttributeConverter<X>, X>` — the base every `String`-column
  converter test extends, the number, temporal and `Y`/`N` families included
* `__JoinedStringAttributeConverter_Test<CONVERTER, …>`

## Attribute enums

| Class | What it verifies |
| --- | --- |
| `__AttributeEnum_Test<ENUM, ATTRIBUTE>` | no `null` and no duplicate attribute values — two real `@Test` methods a subclass inherits |
| `__AttributeEnum_Test.__OfStringTest<E>` | the same, for a `String`-valued enum |
| `__AttributeEnumConverter_Test<…>` | the above, and round-trips every constant through its converter, in two `@Nested` classes (`ConvertToDatabaseColumnTest`, `ConvertToEntityAttributeTest`) |
| `__AttributeEnumConverter_Test.__OfStringTest<…>` | the same, for a `String`-valued enum |

`__AttributeEnum_TestUtils` offers the same traversals, including random constant selection, to tests which do not
extend those classes. `__AttributeEnum_Test` also exposes `applyEnumConstantStream`, `acceptEnumConstantStream`,
`applyAttributeValueStream` and `acceptAttributeValueStream` to subclasses.
