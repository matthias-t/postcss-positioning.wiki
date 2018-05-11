## Table of contents

#### 1 &nbsp; [Installation](#1--installation-1)
 &nbsp; 1.1 &nbsp;[PostCSS](#11-postcss) <br>
 &nbsp; 1.2 &nbsp;[postcss-positioning](#12-postcss-positioning)

#### 2 &nbsp; [Options](#2--options-1)

---


# 1 &nbsp; Installation

## 1.1 &nbsp;PostCSS

[postcss]: https://github.com/postcss/postcss
[setup]:   https://github.com/postcss/postcss#usage

`postcss-positioning` is a plugin for [PostCSS][postcss], a CSS post-processing tool, that you probably already use for [autoprefixer](https://github.com/postcss/autoprefixer). If not, you can find instructions on how to setup PostCSS for your environment in its [repository][setup].

## 1.2 &nbsp;postcss-positioning
First, install postcss-positioning and its peerDependency.
```bash
npm install --save-dev postcss-positioning postcss-calc
```
Then, add them as a plugin to your PostCSS setup. For example, if you are using Webpack, your `.postcss.config.js` could look like:
```js
module.exports = {
    plugins: [
        require('postcss-positioning')({ /* options */ }),
        require('postcss-calc')
    ]
}
```
Note that [postcss-calc](https://github.com/postcss/postcss-calc) has to run *after* postcss-positioning. 


# 2 &nbsp; Options

*Note: `dev` and `warn` options are currently unimplemented*

#### `reset`

> Boolean. Default is `true`

Prepend a [CSS reset](https://github.com/shannonmoeller/reset-css). Without the reset, default margins and padding might alter the positioning.

#### `dev`

> Boolean. Default is `false`

Visualize how all elements are positioned on the page, to debug or showcase your work.

#### `warn`

> String. `'all'`, `'same'` or `'none'`. Default is `'same'`

Warn when using properties that may interfere with postcss-positioning, like `width`, `height`, `position`, `margin`...
- `'all'`: always warn
- `'same'`: only warn when `horizontal` or `vertical` are used on the same element
- `'none'` or `false`: never warn
