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
  span > "Hello Expressive";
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
    Child1(foo `bar`); //named template, shorthand for text props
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
    lorem = ipsum;
    something = "else";

    Child1(foo `bar`) > "Hello";
    Child2(bar = baz) > "World";
  }
}
```

### What about nested elements? That usually sucks.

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
  SomeComponent(some `prop`) >>
    Child1(foo `bar`) >>
      Child2(bar = baz) >>
        Child3 > "Actually that wasn't so hard."
}
```

### Try this on for size. Conditional components.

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
      InnerComponent > "Hey Whatsup";

    if(showFirstNotSecond)
      TheFirstOne > "Hey I'm the first one";
    else
      TheSecondOne > "I'm actually the second one";
  }
}
```

### Oh you think you're cool huh? Make components from an array tough guy.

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
      //named template, shorthand for element & innerText;
  }
}
```