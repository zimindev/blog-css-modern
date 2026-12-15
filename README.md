# Modern CSS: Nesting, @layer, @scope and color-mix() 🚀

![Modern CSS: Nesting, @layer, @scope and color-mix()](cover.png)

> Native nesting, cascade layers, scoped styles, oklch() and color-mix(): modern CSS features that replace parts of Sass.

📖 Read on the blog: [blog.zimin.dev/modern-css-nesting-layers-scope-and-color-mix](https://blog.zimin.dev/modern-css-nesting-layers-scope-and-color-mix/)

▶️ Live demo: [zimindev.github.io/blog-css-modern](https://zimindev.github.io/blog-css-modern/)

Hi, friends! CSS has changed a lot in recent years. Many things we used to install Sass for now work right in the browser. Let's look at the most useful ones.

## Native nesting

```html
<article class="card">
  <h3>Modern CSS</h3>
  <p>Hover over the card.</p>
  <a href="#">Read more</a>
</article>
```

```css
.card {
  --main: oklch(62% 0.19 260);

  padding: 24px;
  border: 2px solid var(--main);
  border-radius: 16px;

  h3 { margin-top: 0; }

  a { color: color-mix(in oklch, var(--main), white 40%); }

  &:hover {
    background: color-mix(in oklch, var(--main), transparent 80%);
  }

  @media (width < 600px) {
    padding: 16px;
  }
}
```

The `&` sign means the parent selector. One difference from Sass: you cannot glue class names together, so `&__title` does not work in native CSS.

## oklch() and color-mix()

`oklch()` describes a colour by lightness, chroma and hue. Colours with the same lightness look about equally bright to the eye, which is not true for HSL. `color-mix()` blends two colours, so you can get shades from one variable, as in the card above.

## Cascade layers: @layer

Layers set the priority of whole groups of styles. A later layer wins over an earlier one, whatever the specificity:

```css
@layer reset, components, utilities;

@layer components {
  #promo .button { color: white; }
}

@layer utilities {
  .text-red { color: red; } /* wins, although it is only one class */
}
```

Remember: styles outside any layer are stronger than all layers. This is handy for overriding a framework: `@import url("framework.css") layer(framework);`

## Scoped styles: @scope

```css
/* only inside .post, but not inside .comments */
@scope (.post) to (.comments) {
  a { text-decoration: underline; }
  img { border-radius: 8px; }
}
```

## Is it safe to use?

Nesting, `@layer`, `oklch()` and `color-mix()` work in all current major browsers. `@scope` is newer, so check its support first. An unsupported feature can be wrapped in a condition:

```css
@supports (color: oklch(60% 0.2 260)) {
  .button { background: oklch(60% 0.2 260); }
}
```

Read more: [CSS nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting) and [@layer](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) on MDN.

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-native-nesting.html](examples/01-native-nesting.html)
- [02-native-nesting.css](examples/02-native-nesting.css)
- [03-cascade-layers-layer.css](examples/03-cascade-layers-layer.css)
- [04-scoped-styles-scope.css](examples/04-scoped-styles-scope.css)
- [05-is-it-safe-to-use.css](examples/05-is-it-safe-to-use.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
