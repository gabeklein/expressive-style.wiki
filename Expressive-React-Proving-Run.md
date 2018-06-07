## How does Expressive stack up against JSX?

Here we're going to rapid-fire apples-for-apples comparisons between JSX and equivalent Expressive code. That way you can get a sense of why expressive is easier on the eyes. If you want to understand what you're looking at, check the wiki for a step-by-step run down.

Only examples here are ones where JSX *is even comparable* in functionality without being full blown components.

### Hello World

```js
//JSX
var Hello = () => (
  <span>Hello World</span>
)

//Expressive React
var Hello = () => do {
  //left hand side of `>` is non-parsed simple child of element.
  //Anything can go there, vars, math, calls, etc.

  span > "Hello Expressive";
}
```

### Hello Somebody

```js
//JSX
var Hello = ({ name }) => (
  <span>Hello {name}</span>
)

//Expressive React
var Hello = ({ name }) => do {
  //named template, shorthand for element with innerText
  //converts to simple string if no insertions present, so use it anywhere

  span `Hello ${name}`;
}
```

### Let's see props

```js
//JSX
var WithProps = ({ baz }) => (
  <SomeComponent 
    foo = "bar" 
    bar = {baz}
  />
)

///Expressive
var WithProps = ({ baz }) => do {
  //this doesn't actually set any variables
  //name = value as an argument works pretty straight forward

  SomeComponent(
    foo = "bar",
    bar = baz
  );
}
```

### What about children?

```js
//JSX
var WithKids = ({ baz }) => (
  <SomeComponent>
    <Child1 foo = "bar"/>
    <Child2 bar = {baz}/>
  </SomeComponent>
)

///Expressive
var WithKids = ({ baz }) => do {
  SomeComponent, do {
    //named template, also shorthand for text props (when an argument)

    Child1(foo `bar`); 
    Child2(bar = baz);
  }
}
```

### What about children *and* props?

```js
//JSX
var WithBoth = ({ baz, ipsum }) => (
  <SomeComponent
    lorem = { ipsum }
    something = "else">
    <Child1 foo = "bar">Hello</Child1>
    <Child2 bar = {baz}>World</Child2>
  </SomeComponent>
)

///Expressive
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
//JSX
var DeeplyNested = ({ baz, ipsum }) => (
  <SomeComponent some = "prop">
    <Child1 foo = "bar">
      <Child2 bar = {baz}>
        <Child3>When will it end??</Child3>
      </Child2>
    </Child1>
  </SomeComponent>
)

///Expressive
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
//JSX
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

///Expressive
var Conditional = ({ shouldShow, showFirstNotSecond }) => do {
  SomeComponent(some `prop`), do {
    if(shouldShow)
      InnerComponent `Hey Whatsup`;

    if(showFirstNotSecond)
      TheFirstOne `Hey I'm the first one`;
    else
      TheSecondOne `I'm actually the second one`;
  }
}
```

### Iterated Components from an Array

```js
const names = ["Bob", "Rick", "Mike", "Joe"];

//JSX
var Loop = () => (
  <SomeComponent>
    {names.map((name) => (
      <div>Hello {name} nice to meet you!</div>
    ))}
  </SomeComponent>
)

///Expressive
var Loop = () => do {
  SomeComponent, do {
    for(const name of names)
      div `Hello ${name} nice to meet you!`
  }
}
```

And that's it for simple comparisons! Further features can't even be replicated in stateless JSX.
