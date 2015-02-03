It's time to explore the React API.

Given, you have included React as a source in your web page/web application, React should be available as a global object, which is called.. `React`.

```js
console.log('The React global object.', React);
console.log(window.React);
console.log('React and window.React are the same object', React === window.React);
```

This object, React is an `object namespace`, and exposes a bunch of functionality, as it's `API`.
Since the primary focus of React is `re-usable components`, let's start there!

React provides a function called `createClass()`. This method expects a `component specification object`, which has at the minimum, a `render()` method, on it. Thus the following two lines of code, would cause React to throw an error.

```js
var ourComponent = React.createClass();//No input provided.
console.log(ourComponent);//Error would be thrown in the previous statement.
var ourComponent = React.createClass({});//An Empty specification object.
console.log(ourComponent);//Error would be thrown in the previous statement.
```
