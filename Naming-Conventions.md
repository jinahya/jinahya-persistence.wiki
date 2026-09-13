# Naming Conventions

Almost every type in this project begins with underscores. The convention is not written down in the repository, so
what follows is **read off the source**, not quoted from a specification of it. The pattern is consistent enough to
rely on when reading; treat the edge cases as edge cases.

## Leading underscores on type names

| Prefix | Where it appears | Meaning in practice |
| --- | --- | --- |
| `__` | `src/main` | the type you are meant to use — utility holders, annotations, SPI interfaces, abstract bases |
| `___` | `src/main` | one layer *behind* the `__` types: a shared root, an internal helper, or a nested variant |
| `_` | `src/test` | a test fixture — a sample entity, embeddable, enum, or a reference implementation |

Examples of each:

* `__EntityManagerUtils`, `__AttributeEnum`, `__EncryptedAttribute`, `__MappedRgba`, `__Randomizer` — the public
  surface.
* `___HibernateUtils` (package-private, reflective), `___Utils` / `___Base` (package-private test-utils internals),
  `___MappedColor` / `___MappedHueColor` (public, but abstract roots that map no column of their own, or only the
  one their subtypes share), `___MappedColorUtils` (the conversions the mapped classes delegate to), and the nested
  randomizer flavors `___OfPodam`, `___OfInstancio`, `___OfEasyRandom`, `___OfFixtureMonkey`.
* `_SecretEntity`, `_GuardedEntity`, `_RgbaEntity`, `_EncryptionManager`, `_SampleStringAttributeEnum` — fixtures.

So `___` does **not** reliably mean "package-private": `___MappedColor` is public and is the root of the whole colour
hierarchy. What it does reliably mean is *"you do not name this type directly in ordinary use"* — you extend a `__`
subclass of it, or you call a `__` type that delegates to it.

Nested types inside a `__` type follow the same idea one level down, which is why the randomizer flavors carry three
underscores while their enclosing class carries two.

Not every nested type is prefixed. Inside `__StringAttributeConverter`, the concrete leaves are plain
`OfBigDecimal`, `OfInteger`, `OfLong`, `OfFloat`, `OfDouble`, and inside `__SecureAttributeConveter` they are
`OfBytes` and `OfString`. Elsewhere the same idea is spelled `__OfString`, `__OfInteger`, `__OfLong`
(`__AttributeEnum`, `__AttributeEnumConverter`) and `__OfStrings` (`__JoinedStringAttributeConverter`). The
inconsistency is real; go by what the javadoc shows.

### Why the prefixes exist at all

Nothing in the repository states the motive. What is observable is that a prefixed name cannot collide with a type of
the same conceptual name in a consuming project — you can have your own `Randomizer`, `EncryptionService` or
`MappedRgb` next to these — and that the leading underscores sort library types together in an IDE. Every prefixed
type carries a matching Sonar suppression, so the analyzer stays quiet about it:

```java
@SuppressWarnings({
        "java:S101"   // Class names should comply with a naming convention
})
```

`java:S114` is used for interfaces and `java:S100` for methods (the codec methods in
`__EncryptionServiceUtils`, named `int_4`, `uuid_16`, `string_`).

## Trailing double underscores on attribute names

A **trailing** `__` marks an attribute the machinery owns rather than the domain:

| Name | Where |
| --- | --- |
| `…Enc__` | the default name of the ciphertext attribute paired with an `@__EncryptedAttribute` — the annotated attribute's name plus the `Enc__` postfix |
| `encryptionIdentifier__` | `__EncryptedEntity.DEFAULT_ENCRYPTION_IDENTIFIER` (declared; not honored yet) |

## Test class names

Test classes append `_Test` to the type under test, not `Test` — `__AttributeUtils_Test`,
`__EncryptionLifecycle_Test`, `__Randomizer_Exclusion_Test`. A few older ones use the plain form
(`__AttributeEnumTest`, `__AttributeEnumUtilsTest`). Abstract test *bases* published for other projects to extend
keep the `_Test` suffix too — `__AttributeConverter_Test`, `__AttributeEnum_Test` — even though they live in
`src/main`.

## Helper location convention (test-utils)

`jinahya-persistence-test-utils` locates a helper for a target class `Foo` by probing `FooRandomizer` and then
`Foo_Randomizer`, as siblings of `Foo`; likewise for `Instantiator` and `Persister`. See [[Test Support]].

## Maven profile names

Profile ids encode their axis with the same underscore counting, plus the platform generation they target:

| Prefix | Axis |
| --- | --- |
| `__` | persistence provider — `__hibernate-orm-7.4-jakarta-ee-11`, `__eclipselink-5.0-jakarta-ee-11` |
| `___` | validator and CDI — `___hibernate-validator-9.1-jakarta-ee-11`, `___weld-6-jakarta-ee-11` |

Anything added must carry the `-jakarta-ee-11` suffix and actually be certified for that generation. See
[[Build and Profiles]].
