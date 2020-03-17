([Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki))

# 26 Reading: Component Based UI

## Sass Cheatsheet

- Variables
```css
$red: #833;
body {
  color: $red;
}
```
- Nesting
```css
.markdown-body {
  p {
    color: blue;
  }

  &:hover {
    color: red;
  }
}
```
- Mixins
```css
@mixin heading-font {
  font-family: sans-serif;
  font-weight: bold;
}
h1 {
  @include heading-font;
}
```
- Extend
```css
.button {
  ···
}
.push-button {
  @extend .button;
}
```
- Composing
```css
@import './other_sass_file`;
The .scss or .sass extension is optional.
```
