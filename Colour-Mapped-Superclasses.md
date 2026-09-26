# Colour Mapped Superclasses

**Artifact:** `io.github.jinahya:jinahya-persistence-more`
**Package:** `com.github.jinahya.persistence.more.colormodel`

Abstract `@MappedSuperclass`es for colours, of several colour models, sharing one way of addressing their components.
Everything here is derived from [CSS Color Module Level 4](https://www.w3.org/TR/css-color-4/) and
[Level 5](https://www.w3.org/TR/css-color-5/); each class and conversion method links the section it implements.

> **Renamed in the working tree (`0.5.5-SNAPSHOT`).** The package was `…more.color` and is now `…more.colormodel` —
> naming what it holds, which is colour *models*, alongside `temporalinterval` and `orderedrange`. Every class keeps
> its name, its columns and its behaviour, so the upgrade is an import to edit and nothing more.

## The hierarchy

```
___MappedColor                 (root; maps no column of its own)
├── __MappedRgb                red, green, blue
│   └── __MappedRgba           + alpha
├── __MappedCmyk               cyan, magenta, yellow, black
└── ___MappedHueColor          hue
    ├── __MappedHsl            + saturation, lightness
    └── __MappedHwb            + whiteness, blackness
```

`___MappedColorUtils` holds the conversions between the models and sRGB, plus a parser for the hex notation.

`___MappedColor` fixes only what every colour model has in common — a component count, normalized access to each
component, an alpha, and a conversion to and from sRGB — and leaves each model to declare the columns natural to it.
Code which does not care which model a colour is in can still read it and serialize it.

## Columns per model

| Class | Columns | Component count |
| --- | --- | --- |
| `___MappedColor` | *(none)* | abstract |
| `___MappedHueColor` | `hue` | abstract |
| `__MappedRgb` | `red`, `green`, `blue` | 3 |
| `__MappedRgba` | `red`, `green`, `blue`, `alpha` | 3 (alpha is not a component) |
| `__MappedCmyk` | `cyan`, `magenta`, `yellow`, `black` | 4 |
| `__MappedHsl` | `hue`, `saturation`, `lightness` | 3 |
| `__MappedHwb` | `hue`, `whiteness`, `blackness` | 3 |

Every column is `nullable = false`, `insertable = true`, `updatable = true`, and constrained
`@DecimalMin`/`@DecimalMax`. Column and attribute names are exposed as `COLUMN_NAME_*` and `ATTRIBUTE_NAME_*`
constants; component positions as `COMPONENT_INDEX_*`.

## Components

Every component is persisted **normalized**, between `MIN_COMPONENT` (`0.0`) and `MAX_COMPONENT` (`1.0`), with one
exception: a **hue is persisted in degrees**, the unit CSS Color 4 gives it, in `[0.0, 360.0)` — `MIN_HUE` inclusive,
`MAX_HUE` exclusive. `___MappedHueColor` also exposes `getNormalizedHue()`/`setNormalizedHue(double)` for the
`[0, 1]` form.

Values familiar from CSS — eight-bit components, degrees — remain available through `@Transient` accessors alongside:
`getRedAsEightBits()`, `setRedAsEightBits(int)`, and so on, with `MAX_COMPONENT_8_BIT` = `255`.

**The alpha is not a component.** CSS Color 4 models a colour as coordinates in a colour space *plus* an alpha, and
these classes follow it: a component count never includes the alpha, and a model with no alpha column reports
`ALPHA_OPAQUE` (`1.0`). Only `__MappedRgba` maps one.

## The model-agnostic API on `___MappedColor`

| Member | Notes |
| --- | --- |
| `int getComponentCount()` | `@Transient`, abstract |
| `double getComponent(int index)` / `void setComponent(int, double)` | abstract; index-addressed |
| `double[] toComponentArray()` | `@Transient` |
| `double getAlpha()` / `boolean isOpaque()` | `@Transient` |
| `<R> R applySrgb(…)` | abstract; curried `r → g → b → R` |
| `void setSrgb(double r, double g, double b)` | abstract |
| `double[] toComponentArrayInSrgb()` | `@Transient` |
| `String toHexNotation()` | e.g. `#ff000080` |
| `String toLegacyRgbNotation()` | e.g. `rgba(255, 0, 0, 0.5)` |
| `String toModernRgbNotation()` | e.g. `rgb(255 0 0 / 0.5)` |
| `boolean hasSameComponentsAs(___MappedColor other)` | component-wise comparison |

Model-specific serializations: `__MappedHsl.toLegacyHslNotation()` / `toModernHslNotation()`,
`__MappedHwb.toHwbNotation()`, `__MappedCmyk.toLegacyDeviceCmykNotation()` / `toModernDeviceCmykNotation()`.

`protected` helpers for subclasses: `requireValidComponent`, `clampComponent`, `toEightBits`, `fromEightBits`,
`formatNumber`, `formatPercentage`, `formatAlpha`, `requireValidComponentIndex`, and `___MappedHueColor.reduceHue`.

## Converting between models

Everything goes through sRGB, in either direction:

```java
hsl.applySrgb(r -> g -> b -> {
    cmyk.setSrgb(r, g, b);
    return null;
});
```

`___MappedColorUtils` exposes the conversions directly, all curried through `DoubleFunction`:

| Method | Source |
| --- | --- |
| `hslToRgb(h, s, l, fn)` | CSS Color 4 §7.1 |
| `rgbToHsl(r, g, b, fn)` | CSS Color 4 §7.2 |
| `hwbToRgb(h, w, b, fn)` | CSS Color 4 §8.1 |
| `rgbToHwb(r, g, b, fn)` | CSS Color 4 §8.2 |
| `cmykToRgb(c, m, y, k, fn)` | CSS Color 5 §6.1 (the naive conversion) |
| `rgbToCmyk(r, g, b, fn)` | **no normative source** — see below |
| `applyHexNotation(String, fn)` | CSS Color 4 §4.2 |

`applyHexNotation` accepts all four forms CSS Color 4 defines, with or without the leading `#`: `rgb`, `rgba`,
`rrggbb`, `rrggbbaa`. Short forms double each digit, as the spec prescribes — `#f00` is `#ff0000`. When the notation
carries no alpha, `ALPHA_OPAQUE` is applied. It is the counterpart of `toHexNotation()`:

```java
applyHexNotation("#ff000080", r -> g -> b -> a -> {
    rgba.setSrgb(r, g, b);
    rgba.setAlpha(a);
    return null;
});
```

Two conversion notes:

* **sRGB → CMYK has no normative source.** CSS defines only the direction *into* sRGB, so `rgbToCmyk` states its own
  contract: the exact algebraic inverse of the naive forward conversion, under maximum black generation.
* **An achromatic colour has no hue to recover.** The spec's sample code yields `NaN` there, marking the hue a
  *missing component*; `rgbToHsl` yields `MIN_HUE` (`0.0`) instead, which is how a missing hue behaves when it is
  used — nothing in this package can persist a missing component.

## Extending

```java
@Access(AccessType.FIELD)                    // Hibernate infers this; EclipseLink requires it
@Entity
@Table(name = "swatch")
public class Swatch extends __MappedRgba {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
}
```

### Access type — read this before mapping

Every mapped superclass here is annotated `@Access(AccessType.FIELD)`. An entity placing its `@Id` on a getter would
otherwise flip the whole hierarchy to property access, and the `@Transient` accessors alongside each component would
then unmap the components themselves — **every component would silently stop being persisted.** That is not a
hypothetical: removing the annotation makes exactly that happen, and a test in the package pins it.

The annotation binds only the class it sits on. It does not dictate the access type of an entity extending it, and it
does not take `@AttributeOverride` away — an inherited column can still be renamed, from any depth of the hierarchy.
Both are covered by tests, on both providers.

**An entity extending any of these should declare `@Access(AccessType.FIELD)` itself.** Hibernate infers it from the
`@Id` placement and does not need it; EclipseLink does, and without it rejects the entity at deployment with
*"has no primary key specified … mixed access-type"* even though the `@Id` is plainly on a field. One line, and it
works on both.

## What is deliberately not here

* **Missing components.** CSS Color 4 lets a component be `none` — `rgb(none 0 0)` — to mark it missing, which
  matters when interpolating. A component here is a `double` in a `NOT NULL` column and is always present.
* **Clamping.** The spec clamps an out-of-range component rather than rejecting it. These classes **throw**: a
  component is persisted, and quietly storing something other than what a caller asked for is worse, in a database,
  than saying no. Converted values, whose rounding is nobody's fault, are clamped instead.
* **Value equality.** No `equals`/`hashCode` is defined; entities extending these classes keep their own identity.
  Use `hasSameComponentsAs` for a component-wise comparison.
* **Embeddables.** These are mapped superclasses, for entities. Jakarta Persistence does not portably let an
  `@Embeddable` extend a `@MappedSuperclass`.

## Normative sources

| Source | What it governs here |
| --- | --- |
| [CSS Color 4, §5](https://www.w3.org/TR/css-color-4/#numeric-srgb) | sRGB, `rgb()`/`rgba()`, the eight-bit component scale |
| [CSS Color 4, §4.2](https://www.w3.org/TR/css-color-4/#hex-notation) | the hex notation and its short forms |
| [CSS Color 4, §7](https://www.w3.org/TR/css-color-4/#the-hsl-notation) | HSL, and the conversions in §7.1 / §7.2 |
| [CSS Color 4, §8](https://www.w3.org/TR/css-color-4/#the-hwb-notation) | HWB, and the conversions in §8.1 / §8.2 |
| [CSS Color 4, `<hue>`](https://www.w3.org/TR/css-color-4/#typedef-hue) | the hue in degrees, normalized to `[0, 360)` |
| [CSS Color 4, §19](https://www.w3.org/TR/css-color-4/#color-conversion-code) | the sample code every conversion follows |
| [CSS Color 5, §6](https://www.w3.org/TR/css-color-5/#device-cmyk) | `device-cmyk()`, and the naive conversion to sRGB |
| [CSS Values 4](https://www.w3.org/TR/css-values-4/) | `<number>` and `<percentage>`, as serialized |
