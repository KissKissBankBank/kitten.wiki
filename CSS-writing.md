# CSS writing

## Table of contents

1. [Component structure](#components-structure)
2. [BEM methodology](#bem-methodology)
3. [Composition strategies](#composition-strategies)
  * [Variations](#variations)
  * [BEM mixes](#bem-mixes)
  * [Mixins](#mixins)
  * [Utilities / helpers](#utilities--helpers)

## Components structure

We chose to structure our CSS in components. This architecture enables to: 
- prevent global styles leaking and conflicts;
- tie element context to the CSS (which can be handled by preprocessor);
- self-documente design behaviour.

## BEM methodology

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

## Composition strategies

To maintain predictability and portability in our CSS, we have to follow some rules when composing a component.

### Variations

We use a variation when styles don't rely on the component context and are tied to the component directly.

```html
<header class="header">
  <button class="button button--blue">My button</button>
</header>
```
```css
.button {
  /* some styles */
  background-color: white;
}

.button--blue {
  background-color: blue;
}
```
Cons:
- There is no visibility of where it is used.
- We can create side-effects when updating.

Pros:
- It defines explicitly a specific variation.

**Use: theme related styles (color, font-size, etc.).**

### BEM Mixes

We use [BEM Mixes](https://en.bem.info/forum/4/) when styles rely on the component context and are tied to the component parent.

```html
<header class="header">
  <button class="button header__item">My button</button>
</header>
```
```css
.button {
  /* some styles */
  float: none;
}

.header .header__item {
  float: left;
}
```
Cons:
- We can override components variations.

Pros:
- Component is independant.
- Contextual class can be reused.

**Use: layout styles (position, block size, display, etc.).**

### Mixins

We use mixins when the component styles are complex. 

```html
<header class="header">
  <button class="header__button">My button</button>
</header>
```
```scss
$start: left; // Define the css direction

@mixin button-base {
  /* some styles */
}

@mixin button--pull-start {
  @include button-base;

  float: $start;
}

.header__button {
  @include @button--pull-start;

  /* some other styles */
}
```
Cons:
- CSS output is inflated.
- Lots of classes share the same declarations.

Pros:
- The component is independant.

**Use: big components that group theme and layout styles.**

### Utilities / helpers

We use utility classes on a pontual and specific style.

```html
<header class="header">
  <button class="button pull-start">My button</button>
</header>
```

```css
.button {
  /* some styles */

  float: none;
}

.pull-start {
  float: left !important;
}
```
Cons:
- We can create side-effects when updating.

Pros:
- the behaviour is predictible if the utility class is immutable (with the use of !important).

**Use: ponctual and temporary styles.**