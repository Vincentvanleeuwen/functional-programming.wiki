### What is Functional Programming?
## Composition
In functional programming It's necessary to have a good structure to your project. Each function has a different use case, so in many projects there are three important directories.
**Utilities** are functions that you could reuse in any project.
**Helpers** are functions that only can be applied to the current project
**Modules** are all the main functions in the project.
The main concept of composition is that you make small components so that they can be easily reused in different parts of your project.
An example for a project directory is shown below.
```jsx
|-- Utils
|-- Helpers
|-- Modules
| Index.js
| Package.json
```

## Currying

Currying is also a functional pattern. With currying, you can split up your function so it can be used in different user cases.
In the next example you can see a function that hasn't been curried. It takes two values, and it multiplies both values by using the return function.
```jsx
 multiply = (value1, value2) => {
   return value1 * value2;
 }
```
If you were to apply currying to this function, it'd end up something like this.
```jsx
 multiply = value1 => {
  return value2 => {
    return value1 * value2;
  }
 }
```
The reason why we use currying is because if you write it down like this, you can use the function like this:
```jsx
 const multiplyBy3 = multiply(3);
 multiplyBy3(5) // Returns: 15!
```


## Higher Order Functions

Higher Order Functions are pre-defined functions that you can use in certain cases.
The following articles will explain a couple of higher order functions.
 * **[What the Reduce?!](https://github.com/Vincentvanleeuwen/functional-programming/wiki/What-the-Reduce%3F!)**
 * **[Filtering a Reduced Array](https://github.com/Vincentvanleeuwen/functional-programming/wiki/Filtering-a-Reduced-Array)**