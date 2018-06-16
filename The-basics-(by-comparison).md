## How does Expressive stack up against JSX?

Here we're going to rapid-fire apples-for-apples comparisons between JSX and equivalent Expressive code. That way you can get a sense of why expressive is easier on the eyes. If you want to understand what you're looking at, check [here](https://github.com/gabeklein/expressive-react/wiki/Nerdy-Explanation) for a step-by-step run down.

Only examples here are ones where JSX *is even comparable* in functionality without being full blown components. More after the break.

### Hello World

```jsx
var Hello = () => (
  <span>Hello World</span>
)
```
```js
//left hand side of `>` is non-parsed simple child of element.
//Anything (syntax-wise) can go there: variables, maths, calls, etc.
//Expects to evaluate to a String or React.Element

var Hello = () => do {
  span > "Hello Expressive";
}
```

### Hello Somebody

```jsx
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

```jsx
var WithKids = () => (
  <Parent>
    <Child/>
    <GrandChild>
      <GreatGrandChild/>
    </GrandChild>
  </Parent>
)
```
```js
//each `do{}` represents a new context within the element
//it's affixed to, similar to a function body.
//empty parens are optional

var WithKids = () => do {
  Parent(), do {
    Child(); 
    GrandChild, do {
      AwesomeGrandChild;
    };
  }
}
```

### Let's see props

```jsx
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


### Nested Elements (elements wrapping only one child)

```jsx
var DeeplyNested = ({ baz, prop }) => (
  <Parent 
    some = "prop", 
    another = { prop }>
    <Child foo = "bar">
      <GrandChild bar = {baz}>
        <GreatGrandChild>
          <ExcellentGrandChild>When will it end??</ExcellentGrandChild>
        </GreatGrandChild>
      </GrandChild>
    </Child>
  </Parent>
)
```
```js
//right-hand side of `>>` is parsed element-child of left-hand

var DeeplyNested = ({ baz, prop }) => do {
  Parent(
    some `prop`, 
    another = prop
  )
  >> Child(foo `bar`)
  >> GrandChild(bar = baz)
  >> GreatGrandChild 
  >> ExcellentGrandChild `Actually that wasn't so hard.`
}
```

### Spread Props, Truthy Props, and even Object-style inclusions

```jsx
//isSpecial = "true"

var WithPassThroughProps = ({ foo, ...rest }) => (
  <SomeComponent isSpecial { ...rest } />
    <AnotherComponent 
      foo = {foo} 
      bar = "baz" 
      baz = {3} />
  </SomeComponent>
)
```
```js
// you may also indent, format nested elements as you prefer.

var WithPassThroughProps = ({ foo, ...rest }) => do {
  SomeComponent(isSpecial, ...rest) >>
    AnotherComponent(+foo, 
      bar `baz`, 
      baz = 3
    )
}
```

### What about children *and* props?

```jsx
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
//props and children can exist in same space
//assignments are props. Calls, strings, and sequences are elements.

var WithBoth = ({ baz, ipsum }) => do {
  SomeComponent, do {
    lorem = ipsum;
    something = "else";

    Child1(foo `bar`) `Hello`;
    Child2(bar = baz) `World`;
  }
}
```

### Conditional components

```jsx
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
//automatically provides false if untrue without alternate clause
//bracketed can insert a fragment with any number of elements

var Conditional = ({ shouldShow, showFirstNotSecond }) => do {
  SomeComponent(some `prop`), do {

    if(shouldShow)
      InnerComponent `Hey Whatsup`;

    if(showFirstNotSecond)
      TheFirstOne `Hey I'm the first one`;
    else {
      TheSecondOne `I'm actually the second one`;
      BonusElement `And why not bring a friend since it's so easy 💪`;
    }
  }
}
```

### Iterated Components from an Array

```js
const names = ["Bob", "Rick", "Mike", "Joe"];
```
```jsx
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