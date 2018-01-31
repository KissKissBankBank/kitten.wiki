# CSS writing

Prefer using styled components with Radium, rather than CSS. However, Kitten comes with SASS components as well.

## Table of contents

1. [Component structure](#components-structure)
2. [BEM methodology](#bem-methodology)
3. [Composition strategies](#composition-strategies)
  * [Variations](#variations)
  * [BEM mixes](#bem-mixes)
  * [Mixins](#mixins)
  * [Utility helpers](#utility-helpers)
  * [Component's state helpers](#components-state-helpers)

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
<header class="k-Header">
  <button class="k-Button k-Button--blue">My button</button>
</header>
```
```css
.k-Button {
  /* some styles */
  background-color: white;
}

.k-Button--blue {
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
<header class="k-Header">
  <button class="k-Button k-Header__item">My button</button>
</header>
```
```css
.Button {
  /* some styles */
  float: none;
}

.k-Header .k-Header__item {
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
<header class="k-Header">
  <button class="k-Header__button">My button</button>
</header>
```
```scss
$start: left; // Define the css direction

@mixin k-buttonBase {
  /* some styles */
}

@mixin k-buttonPullStart {
  @include k-buttonBase;

  float: $start;
}

.k-Header__button {
  @include k-buttonPullStart;

  /* some other styles */
}
```
Cons:
- CSS output is inflated.
- Lots of classes share the same declarations.

Pros:
- The component is independant.

**Use: big components that group theme and layout styles.**

Learn more on [mixins naming convention](Naming-conventions#sass-mixins).

### Utility helpers

We use utility classes on a ponctual and specific style.

```html
<header class="k-Header">
  <button class="k-Button k-u-pullStart">My button</button>
</header>
```

```css
.k-Button {
  /* some styles */

  float: none;
}

.k-u-pullStart {
  float: left !important;
}
```
Cons:
- We can create side-effects when updating.

Pros:
- the behaviour is predictible if the utility class is immutable (with the use of !important).

**Use: ponctual and temporary styles.**

Learn more on [utilities naming conventions](Naming-conventions#utility-classes).

### Component's state helpers

Based on : https://github.com/suitcss/suit/blob/master/doc/naming-conventions.md#is-stateOfComponent.

We use component's state classes to reflect changes on a component. It is mainly dedicated to JavaScript use. State classes should never be used alone: they are tied to a component. 

These classes are meant to describe a behaviour and not an object. So:
- Same state class name can be used on different components.
- Every component have to define its own state classes.
- A state class cannot be styled directly.
- A state class is an adjoining class.

```html
<nav class="k-Dropdown is-expanded">
  <ul>
   <li>item 1</li>
   <li>item 1</li>
  </ul>
</nav>
```

```scss
.k-Dropdown {
  /* some styles */
}

// This is bad, THE DARK SIDE :(
.is-expanded {
  /* some styles */
}

// This is far more better and predictable :)
.k-Dropdown.is-expanded {
  /* some styles */
}
```

As you can see, we could have several `is-opened` state class on different components, but, as we scoped the state class, the style is still predictible.

```html
<article class="k-Post is-expanded"></article>
<ul class="k-Prices is-expanded"></ul>
```

```scss
.k-Post {
  /* some styles */

  display: none;
}

.k-Post.is-expanded {
  display: block;
}

.k-Prices {
  /* some styles */

  justify-content: center;
}

.k-Prices.is-expanded {
  /* some styles */

  justify-content: space-around;
}
```

Cons: 
- We can override easily a state class if we don't follow the rules defined above.

Pros:
- Component's state class names are really explicite. They can be tied to the component behaviour, so it is very useful in JavaScript.

**Use: only on styles that are depending on a state/behaviour.**

Learn more on [component's state naming](Naming-conventions#components-state-classes)

