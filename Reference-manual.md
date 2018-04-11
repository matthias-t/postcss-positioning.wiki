## Table of contents

#### 1 &nbsp; [Getting Started](#1--getting-started-1)
 &nbsp; 1.1 &nbsp;[Installation](#11-installation) <br>
 &nbsp; 1.2 &nbsp;[Usage](#12-usage) <br>
 &nbsp; 1.3 &nbsp;[Options](#13-options)

#### 2 &nbsp; [Syntax](#2--syntax-1)
 &nbsp; 2.1 &nbsp;[`horizontal` and `vertical`](#21-basic-syntax) <br>
 &nbsp; 2.2 &nbsp;[Stretch units](#22-stretch-units) <br>
 &nbsp; 2.3 &nbsp;[Padding](#23-stretch-units)

#### 3 &nbsp;[`align`](#2--align-1)
 &nbsp; 3.1 &nbsp;[The `align` keyword](#31-the-align-keyword) <br>
 &nbsp; 3.2 &nbsp;[First and last margins](#32-spacing-the-first-and-last-children)



# 1 &nbsp; Getting Started

## 1.1 &nbsp;Installation
```bash
npm install postcss-positioning --save-dev
```

## 1.2 &nbsp;Usage
```js
postcss = require('postcss')
positioning = require('postcss-positioning')

postcss([
    positioning({
        strict: true,
        dev: false
    })
])
```
See [PostCSS] docs for examples for your environment.

## 1.3 &nbsp;Options

*Note: options are currently unimplemented*

#### `strict`

Warn when using properties that may interfere with PostCSS-Positioning like `width` and `height`.

#### `dev`

Visualize how all elements are positioned on the page. Great for debugging or showcasing your work.



# 2 &nbsp; Syntax

## 2.1 &nbsp;`horizontal` and `vertical`

```css
.element {
  horizontal: right width left;
  vertical: top height bottom;
}
```
The values specify space before, size, and space after on both axes.

***

<img alt="centered element" src="https://github.com/matthias-t/postcss-positioning/blob/master/img/illustration1.svg" width="65%">

#### Without postcss-positioning
```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
}

.child {
  height: 200px;
  width: 200px;
}
```
Well, there's [lots of ways](https://stackoverflow.com/questions/19461521/how-to-center-an-element-horizontally-and-vertically).
#### With postcss-positioning
```css
.child {
  horizontal: 1s 200px 1s;
  vertical: 1s 200px 1s;
}
```
The childrens position should not be defined by style on the parent.


## 2.2 &nbsp;Stretch units

> "*Huh, what is `1s`?*"

Sometimes, you do not want to specify exact values for lengths, but you are interested in relations between them.

That's essentially what happens when you center stuff — you don't care how long exactly the space before and after the element is. But you want to express that they should be equal.

***

Want an element to take up two thirds of the space of its container to the right?

<img alt="element taking up two thirds of its container to the right" src="https://github.com/matthias-t/postcss-positioning/blob/master/img/illustration2.svg" width="65%">

```css
.element {
  horizontal: 1s 2s 0;
  vertical: 0 1s 0;
}
```

When you specify lengths with stretch units, the remaining space will be distributed between them.


## 2.3 &nbsp;Padding

> "*How can I achieve padding?*"

Let's say you have an element. There should be space between your element and the text inside it. So you want text inside it that has not the same size as your element.

Sounds to me like you actually have two elements. Your parent, and your text. And they have different sizes. And you want to 'cheat' to have one less element in your markup. *You should have two elements where you can see two elements.*

***

#### Without postcss-positioning

<img alt="p with padding" src="https://github.com/matthias-t/postcss-positioning/blob/master/img/illustration4.svg" width="65%">

```html
<div class="parent">
    I am a cheater. I should be two elements.
</div>
```
```css
.parent {
    width: 200px;
    height: 200px;
    padding: 20px;
}
```

#### With postcss-positioning

<img alt="p inside div with margin" src="https://github.com/matthias-t/postcss-positioning/blob/master/img/illustration3.svg" width="65%">


```html
<div class="parent">
    <p>
        I am explicitly a different size than my parent.
    </p>
</div>
```
```css
.parent {
    horizontal: 0 200px 0;
    vertical: 0 200px 0;
}

.parent p {
    horizontal: 20px 1s 20px;
    vertical: 20px 1s 20px;
}
```

You may think this is cluttered, or too explicit. You mustn't agree with this. I think there are two elements there, so I want to have two elements in the markup.


# 3 &nbsp;`align`

## 3.1 &nbsp;The `align` keyword

`align`: elements should follow one another on this axis.

- The space before and space after the element turn into margins. Be aware of [margin collapsing](https://css-tricks.com/what-you-should-know-about-collapsing-margins/).
- You **can't use stretch** lengths on the axis `align` is used on.

***

Let's say you're trying to vertically align elements one after another in a container. You also want each element to have a top margin of 20px.

#### Without postcss-positioning
```css
.child {
  display: block;
  margin: 20px 0 0 0;
  height: 200px;
}
```
#### With postcss-positioning
```css
.child {
  horizontal: 0 1s 0;
  vertical: 20px 200px 0 align;
}
```

Notice how the fact that the element's width takes up the whole space is explicit. Also note that this is a pretty simple example, where vanilla CSS remains pretty much uncluttered. It would be less so if the element also had to be horizontally centered and take up half the space (`horizontal: 1s 2s 1s;`).


## 3.2 &nbsp;First and last margins

You can specify two optional values after `align`, the space before the first child and after the last child.

***

Suppose you are in same situation as before, but you'd like the first and last elements to touch the container. You could use the `:first-child` and `:last-child` pseudo-selectors, but they are *way* too inconvenient. Luckily, postcss-positioning provides a shortcut for this purpose.

#### Without postcss-positioning
```css
.child {
    display: block;
    margin: 20px 0 0 0;
    height: 200px;
}
.child:first-child {
    margin-top: 0;
}
.child:last-child {
    margin-bottom: 0;
}
```

#### With postcss-positioning
```css
.child {
    horizontal: 0 1s 0;
    vertical: 20px 200px 0 align 0 0;
}
```