1.  What is the difference between var, let, and const?

JavaScript provides three ways to declare variables: var, let, and
const, but they differ in scope, hoisting behaviors, and re-assignment
rules.

var is old, works in a function/global scope, and you can re-declare it.
let works in block scope, you can change its value, but can’t re-declare
in the same block. const is also block scope, but once you set a value,
you can’t reassign it.

2.  What is the difference between map(), forEach(), and filter()?

forEach() → just runs a function for each item (no new array). map() →
changes each item and returns a new array. filter() → picks only items
that match a condition and returns a new array.

3.  What are arrow functions in ES6?

Arrow functions are short and simple functions. You don’t need function
or even return if it’s one line. let multiply = (a, b) => a * b;

4.  How does Destructuring assignment work in ES6?

Destructuring lets you quickly pull values out of arrays or objects into
variables.

const [x, y] = [1, 2]; const {name, age} = {name: “Rahim”, age: 25};

5.  Explain template literals in ES6. How are they different from string
    concatenation?

Template literals use backticks (``) and let you add variables easily
with ${}. Much easier than using + for string join.

let name = “Jhanku”; console.log(Hello, ${name}!);
