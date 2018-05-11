This page contains internal documentation. It lays out the main steps of processing done by this plugin. For more details about each step, refer to the [tests](https://github.com/matthias-t/postcss-positioning/tree/master/test). If you think this is outdated, please open an issue.

## Table of contents

#### 1 &nbsp; [Processing](#1--processing-1)

#### 2 &nbsp; [CSS output](#2--css-output-1)


---


# 1 &nbsp; Processing

Let's take an example CSS rule and go through the process.
```css
a {
  horizontal: 10px 1s 10em;
  vertical: 1s 10vw 1s;
  color: red;
}
```
First, the CSS rule is parsed by `Position.parse()` (*cf*. [`src/position/parse/`](https://github.com/matthias-t/postcss-positioning/tree/master/src/position/parse)) and relevant information is stored in a `Position` object, which takes this form:
```js
{
    horizontal: {
        before: '10px',
        size: '1s',
        after: '10em'
    },
    vertical: {
        before: '1s',
        size: '10vw',
        after: '1s'
    }
}
```
In the process, the `horizontal` and `vertical` declarations are removed, and the CSS rule becomes:
```css
a {
  color: red;
}
```
Then, `Position.prototype.stretch()` (*cf*. [`src/position/stretch.js`](https://github.com/matthias-t/postcss-positioning/blob/master/src/position/stretch.js)) transforms stretch units in our `Position` object into `calc` expressions.
```js
{
    horizontal: {
        before: '10px',
        size: 'calc((99.9% - (10px + 10em)) * 1 / (1))',
        after: '10em'
    },
    vertical: {
        before: 'calc((99.9% - (10vw)) * 1 / (1 + 1))',
        size: '10vw',
        after: 'calc((99.9% - (10vw)) * 1 / (1 + 1))'
    }
}
```
This makes at least one length become obsolete. `Position.prototype.strip()` (*cf*. [`src/position/strip.js`](https://github.com/matthias-t/postcss-positioning/blob/master/src/position/strip.js)) will strip the last calc expression (because outputting non-calc lengths is preferred whenever possible) from each direction in our `Position` object. 
```js
{
    horizontal: {
        before: '10px',
        after: '10em'
    },
    vertical: {
        before: 'calc((99.9% - (10vw)) * 1 / (1 + 1))',
        size: '10vw'
    }
}
```
> *Note:* yes, processing the `calc()` expression for `horizontal.size` could have been omitted in the first place. But the performance benefits would not be worth the effort and the loss of brevity.

Finally, `process()` takes our `Position` object and prepends the necessary CSS declarations to our rule, as described in the next section.
```css
a {
  position: absolute;
  left: 10px;
  right: 10em;
  top: calc((99.9% - (10vw)) * 1 / (1 + 1));
  height: 10vw;
  color: red;
}
```

# 2 &nbsp; CSS output

```
// TODO
```
