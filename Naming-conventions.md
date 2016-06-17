# Naming conventions

## CSS

### Class names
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

## Sass

### File names

```
_vertical-rhythm.scss
```

- Names are prefixed with `_` (as they are Sass partials).
- Names are written in lower case.
- Words within the names are separated by a hyphen (-).

### Variable and map keys names

```sass
$k-variable: value;
$k-map: (
  first-variable: value,
  second-variable: another-value
);
```

- Names are prefixed with `k-` (as they are Sass partials).
- Names are written in lower case.
- Words within the names are separated by a hyphen (-).

### Sass function names

```sass
@function k-my-function {
  // Fantastic code.
}
```

- Names are prefixed with `k-` (as they are Sass partials).
- Names are written in lower case.
- Words within the names are separated by a hyphen (-).


### Sass mixin names

#### With selector output

```sass
@mixin k-BlockName {
  // A mixin that lets off a firework.
}
```

- Names are prefixed with `k-` (as they are Sass partials).
- Names are written in UpperCamelCase (to match with the block class name).

#### With properties output

```sass
@mixin k-blockLayout {
  // A mixin that produces some music.
}
```