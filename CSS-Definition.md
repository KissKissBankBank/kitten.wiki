# CSS Definition
## Table of contents

1. [Typography](#typography)

## Typography

1. [Component structure](#components-structure)
2. [BEM methodology](#bem-methodology)
3. [Composition strategies](#composition-strategies)
  * [Variations](#variations)
  * [BEM mixes](#bem-mixes)
  * [Mixins](#mixins)
  * [Utility helpers](#utility-helpers)
  * [Component's state helpers](#components-state-helpers)
We use a [modular scale](http://alistapart.com/article/more-meaningful-typography) to generate a `font-size` and a `line-height` css declarations from a ratio.

The mixin `k-TypographyFontSize`, that helps you to do that, is based on [Modular Scale](http://www.modularscale.com). 
You have to setup a global `$k-typography` variable to use the mixin:
```sass
// This is the basic setup on KissKissBankBank & Co platforms
$k-typography: k-typography-definition((
  root: 16px,
  font-size: 1rem,
  font-weight: 400,
  line-height: 1.5rem,
  scale-multiplier: $major-second
));
```