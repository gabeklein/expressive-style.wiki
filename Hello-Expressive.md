
## So, how do we actually make elements with expressive?

Let's start simple. Imagine we are in a stateless component function and we want to return some react elements. Usually we would accomplish it like this.

```js
import React from "react";

const SayHello = () => (
    <span>Hello World</span>
)

```

Ok, so how can we do this differently?
### Meet the `do` expression 
> Something you may have never seen before but are going to see now a *lot* of, in this syntax, is the Do-Expression. It's basically a ` do {} while(_) ` statement but without the `while`. It only exists because of [this proposal](https://github.com/tc39/proposal-do-expressions) and usable in babel with [this plugin](https://babeljs.io/docs/plugins/transform-do-expressions/). 
>
> Read it? Well maybe you'll agree with me then... The use-case is kinda weak. So, I did what any other enterprising developer would do: I went all eminent-domain on it and build something better. 😤

Anyway the expression looks like this. `do { /* do stuff */ }` What's crucial about this piece is that, inside of it, you can put anything you want in it, like functions, statements (e.g. `if` and `for`), and etc. However, outwardly it's an **expression**. This means it can be returned, used in arguments, and assigned to variables. You'll see why this is cool in a second, I promise.

Let's do that same thing with expressive.

```js
// import 👻

const SayHello = () => do {
    span > "Hello World"
}
```
> So, here's where the `do { }` makes the ✨ happen. `do` is telling babel to start interpreting everything inside the brackets `{}` as expressive-react. This effectively makes expressive a [DSL (Domain Specific Language)](https://en.wikipedia.org/wiki/Domain-specific_language). Think of it like how `<script>` & `<style>` tags tell html that *"everything inside is a separate language"* or how `/regex/` is it's own syntax within the slashes, but returns a javascript object as the output of what that code described.

### Hey backup I saw that! Or rather... I didn't see it.
**Where's the `react` import?**

Oh you don't need that. Expressive already imported react and is using `createElement` it destructured out for its own use. [so yea.](https://i.imgur.com/u1WO1ci.jpg)
<br />
<br />

## How do I make my classes?


# Pardon the construction 🏗
This page is WIP but more on the way soon!