# Typography

We use a [modular scale](http://alistapart.com/article/more-meaningful-typography) to generate a `font-size` and a `line-height` css declarations from a ratio.

The mixin `k-TypographyFontSize`, that helps you to do that, is based on [Modular Scale](http://www.modularscale.com).  
Your ratio is `1.125` on a basis of `1em`.  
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

```sass
step: 1 -> font-size: 18px;
step: 0 -> font-size: 16px;
step: -1 -> font-size: 14.2px;
```