## So, how do we actually make elements with expressive?

Let's start simple. Imagine we are in a stateless component function and we want to return some react elements. Usually we would accomplish it like this.

```js
import React from "react";

const SomeElement = () => (
    <MyElement>
)
```

Ok, so how can we do this differently?
<br /><br />

### Meet the `do` expression 
> Something you may have never seen before but are going to see now a *lot* of, in this syntax, is the Do-Expression. It's basically a ` do {} while(_) ` statement but without the `while`. It only exists because of [this proposal](https://github.com/tc39/proposal-do-expressions) and usable in babel with [this plugin](https://babeljs.io/docs/plugins/transform-do-expressions/). 
>
> Read it? Well maybe you'll agree with me then... The use-case is kinda weak. So, I did what any other enterprising developer would do: I went all eminent-domain on it and build something better. 😤

Anyway the expression looks like this. `do { /* do stuff */ }` What gives this expression so much protential is that, inside of it, you can put anything you want. Insert functions, statements (e.g. `if` and `for`), and etc. However, keep in mind, outwardly it's an **expression**! This means it can be returned, used in arguments, and assigned to variables. You'll see why this is cool in a second, I promise.

Let's do that same thing, as above, with expressive/XJS. <br/><br/>


# Entry Points

> In order to start coding in XJS, we need to enter into its context. 
<br/> When you assign or return with `do { ... }` the result will be effectively the same as when you `return ( <.../> )` 
<br/> Expressive will implictly return any element(s) found in scope. If multiple, will return a fragment with elements in it.

> We'll get into that properly later, but for clarification `Element()` here means one inclusion of an element of its given name. Nothing actually is called as a function (your first example of XJS reinterpeting), and parenthesis are optional.

**basic element output**
```js
  const Element = do {
      WhateverItIs();
  }
```

<br/>

**stateless component**
```js
  const Things = () => do {
      Thing1();
      Thing2;
  }
```

<br/>

## Class components

> When making a component class you can replace the `render` method with one of the same name as the class itself, remenicient a Java/C-family constructor. <br/>
> Methods named as such are essentially converted to `render(){  return do { ... } }`

```js
  class OneWay {
      OneWay(){
          ImGonna;
          Findya;
      }
  }
```
> If you have a class with no name, or simply prefer to, you may also use method `do(){}`.
```js
  const OrAnother = class {
      do(){
        ImGonna;
        GetYa;
        Getya;
        Getya;
      }
  }
```

> Note that there is no `extends Component` declared for these classes. <br/> This is made possible by [babel-plugin-implicit-react-class](https://github.com/gabeklein/expressive-react/tree/master/packages/babel-plugin-implicit-react-class) (included with presets) which detects the `do`, `ClassName`, or `render` method in a given class and assumes it *should* extend `Component`.

<br />

# Pardon the construction 🏗
This page is WIP but more on the way soon!