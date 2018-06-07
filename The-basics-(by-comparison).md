## How does Expressive stack up against JSX?

Here we're going to rapid-fire apples-for-apples comparisons between JSX and equivalent Expressive code. That way you can get a sense of why expressive is easier on the eyes. If you want to understand what you're looking at, check the wiki for a step-by-step run down.

Only examples here are ones where JSX *is even comparable* in functionality without being full blown components.

### Hello World

```js
var Hello = () => (
  <span>Hello World</span>
)
```
```js
//left hand side of `>` is non-parsed simple child of element.
//Anything (syntax-wise) can go there, vars, math, calls, etc.
//Expects string or React.Element

var Hello = () => do {
  span > "Hello Expressive";
}
```

### Hello Somebody

```js
var Hello = ({ name }) => (
  <span>Hello {name}</span>
)
```
```js
//named template, shorthand for element with innerText
//converts to simple string if no insertions present, so use it anywhere

var Hello = ({ name }) => do {
  span `Hello ${name}`;
}
```

### What about children?

```js
var WithKids = () => (
  <SomeComponent>
    <Child1/>
    <Child2>
      <Child3/>
    </Child2>
  </SomeComponent>
)
```
```js
//each `do{}` represents a new context within the element it's affixed to
//empty parenthesis are optional

var WithKids = () => do {
  SomeComponent(), do {
    Child1(); 
    Child2, do {
      Child3;
    };
  }
}
```

### Let's see props

```js
var WithProps = ({ baz }) => (
  <SomeComponent 
    foo = "bar" 
    bar = {baz}
    baz = "foo"
  />
)
```
```js
//this doesn't actually set any variables
//name = value as an argument works pretty straight forward
//named template, also shorthand for text props (when an argument)

var WithProps = ({ baz }) => do {
  SomeComponent(
    foo = "bar",
    bar = baz,
    baz `foo`
  );
}
```

### Spread Props, Truthy Props, and object-style inclusions

```js
//isSpecial = "true"

var WithPassThroughProps = ({ foo, ...rest }) => (
  <SomeComponent isSpecial { ...rest } />
    <AnotherComponent 
      foo = {foo} 
      bar = "baz" 
      baz = 3 />
  </SomeComponent>
)
```
```js
var WithPassThroughProps = ({ foo, ...rest }) => do {
  SomeComponent(isSpecial, ...rest), do {
    AnotherComponent(
      +foo, 
      bar `baz`, 
      baz = 3
    )
  }
}
```

### What about children *and* props?

```js
var WithBoth = ({ baz, ipsum }) => (
  <SomeComponent
    lorem = { ipsum }
    something = "else">
    <Child1 foo = "bar">Hello</Child1>
    <Child2 bar = {baz}>World</Child2>
  </SomeComponent>
)
```
```js
var WithBoth = ({ baz, ipsum }) => do {
  SomeComponent, do {
    //props and children can exist in same space
    //assignments are props. Calls, strings, and sequences are elements.

    lorem = ipsum;
    something = "else";

    Child1(foo `bar`) `Hello`;
    Child2(bar = baz) `World`;
  }
}
```

### Nested Elements (elements wrapping only one child)

```js
var DeeplyNested = ({ baz, ipsum }) => (
  <SomeComponent some = "prop">
    <Child1 foo = "bar">
      <Child2 bar = {baz}>
        <Child3>When will it end??</Child3>
      </Child2>
    </Child1>
  </SomeComponent>
)
```
```js
var DeeplyNested = ({ baz, ipsum }) => do {
  //right-hand side of `>>` is parsed element-child of left-hand

  SomeComponent(some `prop`) >>
    Child1(foo `bar`) >> 
      Child2(bar = baz) >>
        Child3 `Actually that wasn't so hard.`
}
```

### Conditional components

```js
var Conditional = ({ shouldShow, showFirstNotSecond }) => (
  <SomeComponent some = "prop">
    {shouldShow &&  
      (<InnerComponent>Hey Whatsup</InnerComponent>)
    }
    {showFirstNotSecond
      ? (<TheFirstOne>Hey Im the first one</TheFirstOne>) 
      : (<TheSecondOne>Im actually the second one</TheSecondOne>)
    }
  </SomeComponent>
)
```
```js

var Conditional = ({ shouldShow, showFirstNotSecond }) => do {
  SomeComponent(some `prop`), do {
    //automatically provides false if untrue
    //bracketed can insert a fragment with any number of elements

    if(shouldShow)
      InnerComponent `Hey Whatsup`;

    if(showFirstNotSecond)
      TheFirstOne `Hey I'm the first one`;
    else {
      TheSecondOne `I'm actually the second one`;
      BonusElement `And why bring a friend since it's so easy 💪`;
    }
  }
}
```

### Iterated Components from an Array

```js
const names = ["Bob", "Rick", "Mike", "Joe"];

var Loop = () => (
  <SomeComponent>
    {names.map((name) => (
      <div>Hello {name} nice to meet you!</div>
    ))}
  </SomeComponent>
)
```
```js
var Loop = () => do {
  SomeComponent, do {
    for(const name of names)
      div `Hello ${name} nice to meet you!`
  }
}
```

### But wait, Theres more!
That's it for simple comparisons! Further features can't even be replicated in stateless JSX. Check out next page for more things that expressive can do which JSX outright cannot.