**Prefer using styled components with Radium**, rather than CSS. However, Kitten comes with SASS components as well.


## Table of contents

1. [CSS](#css)

  * [Component classes](#component-classes)
  * [Utility classes](#utility-classes)
  * [Component's state classes](#components-state-classes)
  * [Order's styles](#orders-styles)
  * [Modifiers](#modifiers)

2. [Sass](#sass)

  * [Files](#files)
  * [Variables and map keys](#variables-and-map-keys)
  * [Sass functions](#sass-functions)
  * [Sass mixins](#sass-mixins)
    * [With selector output](#with-selector-output)
    * [With properties output](#with-properties-output)

## CSS

### Component classes
`kitten` uses the BEM methodology the structure and name the CSS. We chose a custom naming scheme based on [Harry Roberts](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)'s reflexions and our own needs:

```css
k-BlockName__elementName--modifier
```

- Names are prefixed with `k-`.
- Blocks matches a kitten component.
- Block names are written in UpperCamelCase (to match future React components).
- Element and modifier names are written in lowerCamelCase.
- An element name is separated from a block name by a double underscore (`__`).
- Modifiers are delimited by double hyphens (`--`).

### Utility classes

Based on: https://github.com/suitcss/suit/blob/master/doc/naming-conventions.md.

Utility classes can be used to create simple structure or temporary pages. Learn more about [how to use utility classes](https://github.com/KissKissBankBank/kitten/wiki/CSS-writing#utilities--helpers).

```css
k-u-pullStart
```

- Names are prefixed with `k-u`.
- Names are written in lowerCamelCase.

### Component's state classes

Based on: https://github.com/suitcss/suit/blob/master/doc/naming-conventions.md.

Component's state classes reflect state changes on a component. Learn more about [how to use component's state classes](CSS-writing#components-state-helpers).

```css
is-widelyOpened
```

- Names are prefixed with `is-`.
- Names are written in lowerCamelCase.

### Order's styles

```scss
.foobar {

  // Position
  display: …;
  position: …;
  top: …;
  right: …;
  bottom: …;
  left: …;
  z-index: …;
  …

  // Boxing
  box-sizing: …;
  width: …;
  height: …;
  min-width: …;
  min-height: …;
  margin: …;
  padding: …;
  …

  // Painting
  outline: …;
  border: …;
  background: …;
  …

  // Typography
  font: …;
  line-height: …; 
  color: …;
  text-align: …; 
  text-transform: …;
  …

  // Other
  cursor: …;
}
```

### Modifiers

#### Buttons

On buttons, we use the periodic table of elements to name buttons: `hydrogen`, `helium`, `lithium`, `beryllium`, `boron`… For example `k-Button--hydrogen`.

[![Periodic table of elements](http://sciencenotes.org/wp-content/uploads/2014/11/PeriodicTableBoilingPoint.png)](http://sciencenotes.org/wp-content/uploads/2014/11/PeriodicTableBoilingPoint.png)

#### Size

We use the following naming for component sizing modifiers:
- `huge`
- `big`
- `default`
- `tiny` 
- `micro` 
- `nano`

Eg:
```css
.k-Button--huge { … }
.k-Button--big { … }
.k-Button--default { … }
.k-Button--tiny { … }
.k-Button--micro { … }
.k-Button--nano { … }
```

## Sass

### Files

```
_vertical-rhythm.scss
```

- Names are prefixed with `_` (as they are Sass partials).
- Names are written in lower case.
- Words within the names are separated by a hyphen (`-`).

### Variables and map keys

```sass
$k-variable: value;
$k-map: (
  first-variable: value,
  second-variable: another-value
);
```

- Names are prefixed with `k-`.
- Names are written in lower case.
- Words within the names are separated by a hyphen (`-`).

### Sass functions

```sass
@function k-namespace-my-function {
  // Fantastic code.
}
```

- Names are prefixed with `k-`.
- Names include the function namespace, which matches the directory where the function is.
- Names are written in lower case.
- Words within the names are separated by a hyphen (`-`).

Example : 
```sass
// kitten/helpers/typography/_typeface-for.scss

@function k-typography-typeface-for {
  // the function body
}
```

### Sass mixins

#### With selector output

```sass
@mixin k-NamespaceBlockName {
  // A mixin that lets off a firework.
}
```

- Names are prefixed with `k-`.
- Names include the mixin namespace, which matches the directory where the mixin is in.
- Names are written in UpperCamelCase (to match with the block class name).

Example : 
```sass
// kitten/atoms/typography/_scale.scss

@mixin k-TypographyScale {
  // the mixin body
}
```
#### With properties output

```sass
@mixin k-namespaceBlockNameHelperMixin {
  // A mixin that produces some music.
}
```

- Names are prefixed with `k-`.
- Names include the mixin namespace, which matches the directory where the mixin is.
- Names are written in lowerCamelCase.

Example : 
```sass
// kitten/helpers/typography/_font-size.scss

@mixin k-typographyFontSize {
  // the mixin body
}
```