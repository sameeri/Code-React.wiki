It's time to explore the React API.

Given, you have included React as a source in your web page/web application, React should be available as a global object, which is called.. `React`.

```js
console.log('The React global object.', React);
console.log(window.React);
console.log('React and window.React are the same object', React === window.React);
```

This object, React is an `object namespace`, and exposes a bunch of functionality, as it's `API`.

Since the primary focus of React is `re-usable components`, let's start there!

React provides a function called `createClass()`.

