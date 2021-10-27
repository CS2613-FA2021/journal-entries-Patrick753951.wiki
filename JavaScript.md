# JavaScript

[HTML](https://github.com/CS2613-FA2021/journal-entries-Patrick753951/wiki/Detial-of-HTML)

# Syntax and semantics

## What JavaScript can do?
1. JavaScript Can Change HTML Content
  - The method is `getElementById()`
2. JavaScript Can Change HTML Attribute Values
3. JavaScript Can Change HTML Styles (CSS)
4. JavaScript Can Hide HTML Elements
5. JavaScript Can Show HTML Elements

## How to Write JavaScript
- In HTML, JavaScript code is inserted between `<script>` and `</script>` tags.
- Scripts can be placed in the `<body>`, or in the `<head>` section of an HTML page, or in both.
```JavaScript
<!DOCTYPE html>
<html>
<head>
<script>
function myFunction() {
  document.getElementById("demo").innerHTML = "Paragraph changed.";
}
</script>
</head>
<body>
<h2>Demo JavaScript in Head</h2>

<p id="demo">A Paragraph</p>
<button type="button" onclick="myFunction()">Try it</button>

</body>
</html>
```

- Scripts can also be placed in the in the `<head>` section of an HTML page, or in both of `<body>` and `<head>`.
```JavaScript
<!DOCTYPE html>
<html>
<body>

<h2>Demo JavaScript in Body</h2>

<p id="demo">A Paragraph</p>

<button type="button" onclick="myFunction()">Try it</button>

<script>
function myFunction() {
  document.getElementById("demo").innerHTML = "Paragraph changed.";
}
</script>

</body>
</html>
```
- Scripts can also be placed in external files
  1. JavaScript files have the file extension `.js`
  2. To use an external script, put the name of the script file in the `src` (source) attribute of a `<script>` tag
  ```JavaScript
  <script src="myScript.js"></script>
  ```
  3. The ***advantage*** of external JavaScript
    - It separates HTML and code
    - It makes HTML and JavaScript easier to read and maintain
    - Cached JavaScript files can speed up page loads

## Comments
- Code after double slashes `//` or between `/*` and `*/` is treated as a comment.
```JavaScript
let x = 5;   // code will be executed
// x = 6;   code will NOT be executed
```

  
## Values, Types, and Operators
- The JavaScript syntax defines two types of values
1. Fixed values which are called Literals
  - The two most important syntax rules for fixed values are
  1. ***Numbers*** are written with or without decimals
  ```JavaScript
  10.50
  1001
  ```
  2. ***Strings*** are text, written within double or single quotes
  ```JavaScript
  "WQC"
  'WQC'
  ```
2. Variable values which are called Variables

### Variables
- There are 3 ways to declare a JavaScript variable
1. Using `var`
2. Using `let`
3. Using `const`

- All JavaScript variables ***must*** be identified with unique names, These unique names are called identifiers
- Identifiers can be short names (like x and y) or more descriptive names (age, sum, totalVolume)
- The general rules for constructing names for variables (unique identifiers) are:
1. Names can contain letters, digits, underscores, and dollar signs
2. Names must begin with a letter
3. Names can also begin with $ and _ (but we will not use it in this tutorial)
4. Names are case sensitive (y and Y are different variables)
5. Reserved words (like JavaScript keywords) cannot be used as names

#### Var
- We declare a JavaScript variable with the `var` keyword
```JavaScript
var carName;
```

- To assign a value to the variable, use the equal sign
```JavaScript
carName = "Volvo";
```

- You can also assign a value to the variable when you declare it
```JavaScript
var carName = "Volvo";
```

- You can declare many variables in one statement.
- Start the statement with `var` and separate the variables by ***comma***
```JavaScript
var person = "John Doe", carName = "Volvo", price = 200;
```
- A declaration can span multiple lines
```JavaScript
var person = "John Doe",
carName = "Volvo",
price = 200;
```

- A variable declared ***without a value*** will have the value `undefined`.

- If you re-declare a JavaScript variable, it will not lose its value, for the example
```JavaScript
var carName = "Volvo";
var carName;
// The variable carName will still have the value `"Volvo"` after the execution of these statements
```

#### let
1. Variables defined with let ***cannot*** be Redeclared
```JavaScript
let x = "John Doe";
let x = 0;
// SyntaxError: 'x' has already been declared
```
  - Redeclaring a variable using the `var` keyword can impose problems.
  ```JavaScript
  var x = 10;
  // Here x is 10

  {
  var x = 2;
  // Here x is 2
  }

  // Here x is 2
  ```

  - Redeclaring a variable using the let keyword can solve this problem
  ```JavaScript
  let x = 10;
  // Here x is 10

  {
  let x = 2;
  // Here x is 2
  }

  // Here x is 10
  ```

  - With let, redeclaring a variable in the same block is NOT allowed
  ```JavaScript
  var x = 2;    // Allowed
  let x = 3;    // Not allowed

  {
  let x = 2;    // Allowed
  let x = 3     // Not allowed
  }

  {
  let x = 2;    // Allowed
  var x = 3     // Not allowed
  }
  ```

  - Redeclaring a variable with let, in another block, IS allowed
  ```JavaScript
  let x = 2;    // Allowed

  {
  let x = 3;    // Allowed
  }

  {
  let x = 4;    // Allowed
  }
  ```

2. Variables defined with let ***must*** be Declared before use
3. Variables defined with let have Block Scope.
  - Variables declared inside a { } block cannot be accessed from outside the block
  ```JavaScript
  {
    let x = 2;
  }
  // x can NOT be used here
  ```

  - Variables declared with the var keyword can NOT have block scope. Variables declared inside a { } block can be accessed from outside the block.
  ```JavaScript
  {
    var x = 2;
  }
  // x CAN be used here
  ```

#### const
1. JavaScript const variables must be assigned a value when they are declared

2. Variables defined with const cannot be Redeclared.
- Redeclaring an existing var or let variable to const, in the same scope, is not allowed
```JavaScript
var x = 2;     // Allowed
const x = 2;   // Not allowed

{
let x = 2;     // Allowed
const x = 2;   // Not allowed
}

{
const x = 2;   // Allowed
const x = 2;   // Not allowed
}
```

- Reassigning an existing const variable, in the same scope, is not allowed
```JavaScript
const x = 2;     // Allowed
x = 2;           // Not allowed
var x = 2;       // Not allowed
let x = 2;       // Not allowed
const x = 2;     // Not allowed

{
  const x = 2;   // Allowed
  x = 2;         // Not allowed
  var x = 2;     // Not allowed
  let x = 2;     // Not allowed
  const x = 2;   // Not allowed
}
```

- Redeclaring a variable with const, in another scope, or in another block, is allowed
```JavaScript
const x = 2;       // Allowed

{
  const x = 3;   // Allowed
}

{
  const x = 4;   // Allowed
}
```

3. Variables defined with const cannot be Reassigned.
```JavaScript
const PI = 3.141592653589793;
PI = 3.14;      // This will give an error
PI = PI + 10;   // This will also give an error
```

4. Variables defined with const have Block Scope.
- Declaring a variable with `const` is similar to `let` when it comes to Block Scope
```JavaScript
const x = 10;
// Here x is 10

{
const x = 2;
// Here x is 2
}

// Here x is 10
```


### Operators
- Arithmetic Operators
1. `+`: Addition
2. `-`: Subtraction
3. `*`: Multiplication
4. `**`: Exponentiation
5. `/`: Division
6. `%`: Modulus (Division Remainder)
7. `++`: Increment
8. `--`: Decrement

- Assignment Operators
1. `=`
2. `+=`
3. `-=`
4. `*=`
5. `/=`
6. `%=`
7. `**=`

- Comparison Operators
1. `==`: equal to
2. `===`: equal value and equal type
3. `!=`: not equal
4. `!==`: not equal value or not equal type
5. `>`: greater than
6. `<`: less than
7. `>=`: greater than or equal to
8. `<=`: less than or equal to
9. `?`: ternary operator

- Logical Operators
1. `&&`: logical and
2. `||`: logical or
3. `!`: logical not

- Type Operators
1. `typeof`: Returns the type of a variable
2. `instanceof`: Returns true if an object is an instance of an object type

- Bitwise Operators
1. `&`: AND
2. `|`: OR
3. `~`: NOT
4. `^`: XOR
5. `<<`: Zero fill left shift
6. `>>`: Signed right shift
7. `>>>`: Zero fill right shift

### Data Type
- JavaScript variables can hold different data types: numbers, strings, objects and more
```JavaScript
let length = 16;                               // Number
let lastName = "Johnson";                      // String
let x = {firstName:"John", lastName:"Doe"};    // Object
```

- JavaScript Types are ***Dynamic***
  - This means that the same variable can be used to hold different data types
  ```JavaScript
  let x;           // Now x is undefined
  x = 5;           // Now x is a Number
  x = "John";      // Now x is a String
  ```

1. String
- A string (or a text string) is a series of characters like "John Doe"
- Strings are written with quotes. We can use single or double quotes
```JavaScript
let carName1 = "Volvo XC60";   // Using double quotes
let carName2 = 'Volvo XC60';   // Using single quotes
```
- We can use quotes inside a string, as long as they don't match the quotes surrounding the string
```JavaScript
let answer1 = "It's alright";             // Single quote inside double quotes
let answer2 = "He is called 'Johnny'";    // Single quotes inside double quotes
let answer3 = 'He is called "Johnny"';    // Double quotes inside single quotes
```

2. Number
- JavaScript has only one type of numbers
- Numbers can be written with, or without decimals
```JavaScript
let x1 = 34.00;     // Written with decimals
let x2 = 34;        // Written without decimals
```
- Extra large or extra small numbers can be written with scientific (exponential) notation
```JavaScript
let y = 123e5;      // 12300000
let z = 123e-5;     // 0.00123
```

3. Booleans
- Booleans can only have two values: `true` or `false`
```JavaScript
let x = 5;
let y = 5;
let z = 6;
(x == y)       // Returns true
(x == z)       // Returns false
```
- Booleans are often used in conditional testing

4. Arrays
- JavaScript arrays are written with square brackets
- Array items are separated by commas
- The following code declares (creates) an array called cars, containing three items (car names)
```JavaScript
const cars = ["Saab", "Volvo", "BMW"];
```
- Array indexes are zero-based, which means the ***first*** item is ***[0]***, second is [1], and so on.

5. Objects
- JavaScript objects are written with curly braces `{}`
- Object properties are written as name:value pairs, separated by commas
```JavaScript
const person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
```

6. Undefined
- In JavaScript, a variable without a value, has the value `undefined`. The type is also `undefined`.
```JavaScript
let car;    // Value is undefined, type is undefined
```
- Any variable can be emptied, by setting the value to undefined. The type will also be undefined
```JavaScript
car = undefined;    // Value is undefined, type is undefined
```

7. Empty Values
- An empty value has nothing to do with `undefined`
- An empty string has both a legal value and a type
```JavaScript
let car = "";    // The value is "", the typeof is "string"
```

### reference
[W3School](https://www.w3schools.com/js/js_variables.asp)

[node.js](https://nodejs.org/en/about/)

## Conditional Statements

### If...Else Statements
- Use the `if` statement to specify a block of JavaScript code to be executed if a condition is true
```JavaScript
if (condition) {
  //  block of code to be executed if the condition is true
}
```

- Use the `else` statement to specify a block of code to be executed if the condition is false
```JavaScript
if (condition) {
  //  block of code to be executed if the condition is true
} else {
  //  block of code to be executed if the condition is false
}
```

- Use the `else if` statement to specify a new condition if the first condition is false.
```JavaScript
if (condition1) {
  //  block of code to be executed if condition1 is true
} else if (condition2) {
  //  block of code to be executed if the condition1 is false and condition2 is true
} else {
  //  block of code to be executed if the condition1 is false and condition2 is false
}
```

### Switch Statements
- The `switch` statement is used to perform different actions based on different conditions.
- Use the `switch` statement to select one of many code blocks to be executed.
```JavaScript
switch(expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
```
- This is how it works
1. The switch expression is evaluated once
2. The value of the expression is compared with the values of each case
3. If there is a match, the associated block of code is executed
4. If there is no match, the default code block is executed

#### The default Keyword
- The `default` keyword specifies the code to run if there is no case match
- The default case does not have to be the last case in a switch block
```JavaScript
switch (new Date().getDay()) {
  default:
    text = "Looking forward to the Weekend";
    break;
  case 6:
    text = "Today is Saturday";
    break;
  case 0:
    text = "Today is Sunday";
}
```

#### The break Keyword
- When JavaScript reaches a `break` keyword, it breaks out of the switch block
- This will stop the execution inside the switch block
- It is not necessary to break the last case in a switch block. The block breaks (ends) there anyway

#### Important notes:
1. If multiple cases matches a case value, the ***first*** case is selected
2. If no matching cases are found, the program continues to the ***default*** label
3. If no default label is found, the program continues to the statement(s) ***after the switch***
4. Switch cases use ***strict*** comparison
- The values must be of the same type to match

### For Loops
- The `for` loop has the following syntax
```JavaScript
for (statement 1; statement 2; statement 3) {
  // code block to be executed
}
```

1. ***Statement 1***
- Statement 1 is executed (one time) before the execution of the code block
- Normally you will use statement 1 to initialize the variable used in the loop (let i = 0)
- This is not always the case, JavaScript doesn't care. Statement 1 is ***optional***
- You can initiate many values in statement 1 
```JavaScript
for (let i = 0, len = cars.length, text = ""; i < len; i++) {
  text += cars[i] + "<br>";
}
```
- You can omit statement 1 (like when your values are set before the loop starts)
```JavaScript
let i = 2;
let len = cars.length;
let text = "";
for (; i < len; i++) {
  text += cars[i] + "<br>";
}
```

2. ***Statement 2***
- Statement 2 defines the condition for executing the code block
- Often statement 2 is used to evaluate the condition of the initial variable
- This is not always the case, JavaScript doesn't care. Statement 2 is also ***optional***
- If statement 2 returns true, the loop will start over again, if it returns false, the loop will end
- If you omit statement 2, you must provide a `break` inside the loop. Otherwise the loop will never end. This will crash your browser

3. ***Statement 3***
- Statement 3 is executed (every time) after the code block has been executed
- Often statement 3 increments the value of the initial variable
- This is not always the case, JavaScript doesn't care, and statement 3 is ***optional***
- Statement 3 can do anything like negative `increment (i--)`, positive `increment (i = i + 15)`, or anything else
- Statement 3 can also be omitted


### For In Loop
- The JavaScript `for in` statement loops through the properties of an `Object`
```JavaScript
const person = {fname:"John", lname:"Doe", age:25};

let text = "";
for (let x in person) {
  text += person[x];
}
```

- The JavaScript `for in` statement can also loop over the properties of an `Array`
```JavaScript
const numbers = [45, 4, 9, 16, 25];

let txt = "";
for (let x in numbers) {
  txt += numbers[x];
}
```

### For Of Loop
- The JavaScript `for of` statement loops through the values of an iterable object
- It lets you loop over iterable data structures such as `Arrays`, `Strings`, `Maps`, `NodeLists`, and more

1. Looping over an Array
```JavaScript
const cars = ["BMW", "Volvo", "Mini"];

let text = "";
for (let x of cars) {
  text += x;
}
```

2. Looping over a String
```JavaScript
let language = "JavaScript";

let text = "";
for (let x of language) {
text += x;
}
```

### While Loops
- The `while` loop loops through a block of code as long as a specified condition is true
```JavaScript
while (i < 10) {
  text += "The number is " + i;
  i++;
}
```

### Do While Loops
- The `do while loop` is a variant of the while loop. This loop will execute the code block once, before checking if the condition is true, then it will repeat the loop as long as the condition is true.
```JavaScript
do {
  text += "The number is " + i;
  i++;
}
while (i < 10);
```

### References
[W3School](https://www.w3schools.com/js/js_if_else.asp)

[node.js](https://nodejs.org/en/about/)

## Functions
- A JavaScript function is a block of code designed to perform a particular task
- A JavaScript function is executed when "something" invokes it (calls it)
```JavaScript
function myFunction(p1, p2) {
  return p1 * p2;   // The function returns the product of p1 and p2
}
```

### Function Syntax
- A JavaScript function is defined with the `function` keyword, followed by a name, followed by parentheses ()
- Function names can contain letters, digits, underscores, and dollar signs (same rules as variables)
- The parentheses may include parameter names separated by commas: (parameter1, parameter2, ...)
- The code to be executed, by the function, is placed inside curly brackets: {}
```JavaScript
function name(parameter1, parameter2, parameter3) {
  // code to be executed
}
```
- Function parameters are listed inside the parentheses () in the function definition.
- Function arguments are the values received by the function when it is invoked.
- Inside the function, the arguments (the parameters) behave as local variables.

### Function Invocation
- The code inside the function will execute when "something" invokes (calls) the function
1. When an event occurs (when a user clicks a button)
2. When it is invoked (called) from JavaScript code
3. Automatically (self invoked)

### Function Return
- When JavaScript reaches a `return` statement, the function will stop executing
- If the function was invoked from a statement, JavaScript will "return" to execute the code after the invoking statement
- Functions often compute a return value. The return value is "returned" back to the "caller"
```JavaScript
let x = myFunction(4, 3);   // Function is called, return value will end up in x

function myFunction(a, b) {
  return a * b;             // Function returns the product of a and b
}
```

### The () Operator Invokes the Function
- Accessing a function without () will return the function object instead of the function result
```JavaScript
function toCelsius(fahrenheit) {
  return (5/9) * (fahrenheit-32);
}
document.getElementById("demo").innerHTML = toCelsius;
```

### Functions Used as Variable Values
- Functions can be used the same way as you use variables, in all types of formulas, assignments, and calculations
```JavaScript
let text = "The temperature is " + toCelsius(77) + " Celsius";
```

### Local Variables
- Variables declared within a JavaScript function, become ***LOCAL*** to the function
- Local variables can only be accessed from within the function
```JavaScript
// code here can NOT use carName

function myFunction() {
  let carName = "Volvo";
  // code here CAN use carName
}

// code here can NOT use carName
```
- Since local variables are only recognized inside their functions, variables with the same name can be used in different functions
- Local variables are created when a function starts, and deleted when the function is completed


### reference
[W3School](https://www.w3schools.com/js/js_functions.asp)

[node.js](https://nodejs.org/en/about/)

## Objects, Arrays, and Classes

### Array
- JavaScript arrays are used to store multiple values in a single variable
- An array is a special variable, which can hold more than one value at a time

#### Creating an Array
```JavaScript
const array_name = [item1, item2, ...];  
```
- Spaces and line breaks are not important. A declaration can span multiple lines
```JavaScript
const cars = [
  item1,
  item2,
  item3
];  
```

- You can also create an array, and then provide the elements
```JavaScript
const cars = [];
cars[0]= "Saab";
cars[1]= "Volvo";
cars[2]= "BMW"; 
```

#### Accessing Array Elements
- You access an array element by referring to the index number
```JavaScript
const cars = ["Saab", "Volvo", "BMW"];
let x = cars[0];    // x = "Saab" 
```

#### Changing an Array Element
```JavaScript
const cars = ["Saab", "Volvo", "BMW"];
cars[0] = "Opel";
```

#### Access the Full Array
- With JavaScript, the full array can be accessed by referring to the array name\
```JavaScript
const cars = ["Saab", "Volvo", "BMW"];
document.getElementById("demo").innerHTML = cars;
```

#### The length Property
- The `length` property of an array returns the length of an array (the number of array elements)
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.length;   // Returns 4
```

#### Accessing the First Array Element
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits[0];    // Returns "Banana"
```

#### Accessing the Last Array Element
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits[fruits.length - 1];  // Returns "Mango"
```

#### Looping Array Elements
- The safest way to loop through an array, is using a `for` loop
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
let fLen = fruits.length;

text = "<ul>";
for (let i = 0; i < fLen; i++) {
  text += "<li>" + fruits[i] + "</li>";
}
text += "</ul>";
```

- You can also use the `Array.forEach()` function
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];

let text = "<ul>";
fruits.forEach(myFunction);
text += "</ul>";

function myFunction(value) {
  text += "<li>" + value + "</li>";
}
```

#### Adding Array Elements
- The easiest way to add a new element to an array is using the `push()` method
```JavaScript
const fruits = ["Banana", "Orange", "Apple"];
fruits.push("Lemon");  // Adds a new element (Lemon) to fruits
```

- New element can also be added to an array using the `length` property
```JavaScript
const fruits = ["Banana", "Orange", "Apple"];
fruits[fruits.length] = "Lemon";  // Adds "Lemon" to fruits
```

#### Array Methods
1. `toString()`: The JavaScript method `toString()` converts an array to a string of (comma separated) array values
2. `join()`: The `join()` method also joins all array elements into a string
3. `pop()`: The `pop()` method removes the last element from an array
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
fruits.pop();  // Removes "Mango" from fruits
```
  - The pop() method returns the value that was "popped out"
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
let x = fruits.pop();  // x = "Mango"
```
4. `push()`: The `push()` method adds a new element to an array (at the end)
  - The push() method returns the new array ***length***
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
let x = fruits.push("Kiwi");   //  x = 5
```
5. `shift()`: The `shift()` method removes the first array element and "shifts" all other elements to a lower index
  - The shift() method returns the value that was "shifted out"
6. `unshift()`: The `unshift()` method adds a new element to an array (at the beginning), and "unshifts" older elements
  - The `unshift()` method returns the new array ***length***
7. `delete`: Elements can be deleted by using the JavaScript operator delete
```JavaScript
const fruits = ["Banana", "Orange", "Apple", "Mango"];
delete fruits[0];           // Changes the first element in fruits to undefined
```
8. `splice()`: The `splice()` method can be used to add new items to an array
9. `concat()`: The concat() method creates a new array by merging (concatenating) existing arrays
10. `slice()`: The slice() method slices out a piece of an array into a new array


### Object
- In JavaScript, almost "everything" is an object
- All JavaScript values, except primitives, are objects

#### JavaScript Primitives
- A primitive value is a value that has no properties or methods
- A primitive data type is data that has a primitive value
- JavaScript defines 5 types of primitive data types
1. `string`
2. `number`
3. `boolean`
4. `null`
5. `undefined`
- Primitive values are immutable (they are hardcoded and therefore cannot be changed)

#### Objects are Variables
- Objects are variables. Objects can contain many values
- Object values are written as `name : value` pairs (name and value separated by a colon)
- It is a common practice to declare objects with the `const` keyword
- A JavaScript object is a collection of `named values`
```JavaScript
const person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
```

#### Creating a JavaScript Object
- There are different ways to create new objects
1. Create a single object, using an object literal
- Using an object literal, you both define and create an object in one statement
- An object literal is a list of name:value pairs (like age:50) inside curly braces {}
```JavaScript
const person = {firstName:"John", lastName:"Doe", age:50, eyeColor:"blue"};
```

- Spaces and line breaks are not important. An object definition can span multiple lines
```JavaScript
const person = {
  firstName: "John",
  lastName: "Doe",
  age: 50,
  eyeColor: "blue"
};
```

- This example creates an empty JavaScript object, and then adds 4 properties
```JavaScript
const person = {};
person.firstName = "John";
person.lastName = "Doe";
person.age = 50;
person.eyeColor = "blue";
```

2. Create a single object, with the keyword `new`
```JavaScript
const person = new Object();
person.firstName = "John";
person.lastName = "Doe";
person.age = 50;
person.eyeColor = "blue";
```

3. Define an object constructor, and then create objects of the constructed type
- Objects are mutable: They are addressed by reference, not by value
```JavaScript
const x = person;  // Will not create a copy of person.
```
- The object x is ***not*** a copy of person. It is person. Both x and person are the ***same object***
- Any changes to x will also change person, because x and person are the same object
```JavaScript
const person = {
  firstName:"John",
  lastName:"Doe",
  age:50, eyeColor:"blue"
}

const x = person;
x.age = 10;      // Will change both x.age and person.age
```

4. Create an object using `Object.create()`

#### JavaScript Properties
- Properties are the values associated with a JavaScript object
- A JavaScript object is a collection of unordered properties
- Properties can usually be changed, added, and deleted, but some are read only

- Accessing JavaScript Properties
- The syntax for accessing the property of an object is
```JavaScript
objectName.property      // person.age
```

```JavaScript
objectName["property"]   // person["age"]
```

```JavaScript
objectName[expression]   // x = "age"; person[x]
```

#### JavaScript for...in Loop
- The JavaScript `for...in` statement loops through the properties of an object
```JavaScript
for (let variable in object) {
  // code to be executed
}
```

#### Adding New Properties
- You can add new properties to an existing object by simply giving it a value
- Assume that the person object already exists, you can then give it new properties

#### Deleting Properties
- The `delete` keyword deletes a property from an object
```JavaScript
const person = {
  firstName: "John",
  lastName: "Doe",
  age: 50,
  eyeColor: "blue"
};

delete person.age;
```

#### Nested Objects
- Values in an object can be another object
```JavaScript
myObj = {
  name:"John",
  age:30,
  cars: {
    car1:"Ford",
    car2:"BMW",
    car3:"Fiat"
  }
}
```

### Classes
- Use the keyword `class` to create a class
- Always add a method named `constructor()`
```JavaScript
class Car {
  constructor(name, year) {
    this.name = name;
    this.year = year;
  }
}
```

#### Using a Class
- When you have a class, you can use the class to create objects
```JavaScript
let myCar1 = new Car("Ford", 2014);
let myCar2 = new Car("Audi", 2019);
```

#### The Constructor Method
- Class methods are created with the same syntax as object methods
- Use the keyword class to create a `class`
- Always add a `constructor()` method
- Then add any number of methods
```JavaScript
class ClassName {
  constructor() { ... }
  method_1() { ... }
  method_2() { ... }
  method_3() { ... }
}
```

#### Class Inheritance
- To create a class inheritance, use the `extends` keyword
- A class created with a class inheritance inherits all the methods from another class
```JavaScript
class Car {
  constructor(brand) {
    this.carname = brand;
  }
  present() {
    return 'I have a ' + this.carname;
  }
}

class Model extends Car {
  constructor(brand, mod) {
    super(brand);
    this.model = mod;
  }
  show() {
    return this.present() + ', it is a ' + this.model;
  }
}

let myCar = new Model("Ford", "Mustang");
document.getElementById("demo").innerHTML = myCar.show();
```
- The `super()` method refers to the parent class
- By calling the `super()` method in the constructor method, we call the parent's constructor method and gets access to the parent's properties and methods

#### Getters and Setters
- Classes also allows you to use getters and setters
- To add getters and setters in the class, use the get and set keywords
```JavaScript
class Car {
  constructor(brand) {
    this.carname = brand;
  }
  get cnam() {
    return this.carname;
  }
  set cnam(x) {
    this.carname = x;
  }
}

let myCar = new Car("Ford");

document.getElementById("demo").innerHTML = myCar.cnam;
```

#### Hoisting
- Unlike functions, and other JavaScript declarations, class declarations are not hoisted
- That means that you must declare a class before you can use it
```JavaScript
//You cannot use the class yet.
//myCar = new Car("Ford")
//This would raise an error.

class Car {
  constructor(brand) {
    this.carname = brand;
  }
}

//Now you can use the class:
let myCar = new Car("Ford")
```

#### Static Methods
- Static class methods are defined on the class itself
- You cannot call a static method on an object, only on an object class
```JavaScript
class Car {
  constructor(name) {
    this.name = name;
  }
  static hello() {
    return "Hello!!";
  }
}

let myCar = new Car("Ford");

// You can calll 'hello()' on the Car Class:
document.getElementById("demo").innerHTML = Car.hello();

// But NOT on a Car Object:
// document.getElementById("demo").innerHTML = myCar.hello();
// this will raise an error.
```

- If you want to use the myCar object inside the static method, you can send it as a parameter

```JavaScript
class Car {
  constructor(name) {
    this.name = name;
  }
  static hello(x) {
    return "Hello " + x.name;
  }
}
let myCar = new Car("Ford");
document.getElementById("demo").innerHTML = Car.hello(myCar);
```

### reference
[W3School](https://www.w3schools.com/js/js_functions.asp)

[node.js](https://nodejs.org/en/about/)

## Anonymous Functions

### Introduction to anonymous functions
- An anonymous function is a function ***without*** a name. An anonymous function is often not accessible after its initial creation
```JavaScript
let show = function () {
    console.log('Anonymous function');
};

show();
```
- function has no name between the function keyword and parentheses ()

### Using anonymous functions
- We often use anonymous functions as arguments of other functions
```JavaScript
setTimeout(function () {
    console.log('Execute later after 1 second')
}, 1000);
```
- We pass an anonymous function into the `setTimeout()` function. The `setTimeout()` function executes this anonymous function one second later

### Immediately invoked function execution
- If you want to create a function and execute it immediately after declaration
```JavaScript
(function() {
    console.log('IIFE');
})();
```

### Arrow functions
- Arrow functions allow us to write shorter function syntax
```JavaScript
hello = () => {
  return "Hello World!";
}
```

- If the function has only one statement, and the statement returns a value, you can remove the brackets and the return keyword
```JavaScript
hello = () => "Hello World!";
```

- if you have only one parameter, you can skip the parentheses as well
```JavaScript
hello = val => "Hello " + val;
```

### reference
[Anonymous Functions](https://www.javascripttutorial.net/javascript-anonymous-functions/)

[Other Materials](https://www.geeksforgeeks.org/javascript-anonymous-functions/)

[W3School](https://www.w3schools.com/js/js_arrow_function.asp)

# Data Structures and Libraries

## Modules
- As our application grows bigger, we want to split it into multiple files, so called “modules”. A module may contain a class or a library of functions for a specific purpose

- But eventually scripts became more and more complex, so the community invented a variety of ways to organize code into modules, special libraries to load modules on demand

1. `AMD`: One of the most ancient module systems, initially implemented by the library `require.js`
2. `CommonJS`: The module system created for `Node.js` server
3. `UMD`: One more module system, suggested as a universal one, compatible with AMD and CommonJS

### What is a module
- A module is just a file. One script is one module
- Modules can load each other and use special directives `export` and `import` to interchange functionality, call functions of one module from another one
- `export` keyword labels variables and functions that should be accessible from outside the current module
- `import` allows the import of functionality from other modules
```JavaScript
// sayHi.js
export function sayHi(user) {
  alert(`Hello, ${user}!`);
}

// main.js
import {sayHi} from './sayHi.js';

alert(sayHi); // function...
sayHi('John'); // Hello, John!
```
- The `import` directive loads the module by path `./sayHi.js` relative to the current file, and assigns exported function `sayHi` to the corresponding variable
- As modules support special keywords and features, we must tell the browser that a script should be treated as a module, by using the attribute `<script type="module">`

### Core module features
1. Always “use strict”
- Modules always work in strict mode. E.g. assigning to an undeclared variable will give an error
```JavaScript
<script type="module">
  a = 5; // error
</script>
```

2. Module-level scope
- Each module has its own top-level scope. In other words, top-level variables and functions from a module are not seen in other scripts
- Modules should export what they want to be accessible from outside and import what they need
- In other words, with modules we use import/export instead of relying on global variables

3. A module is evaluated only the first time when imported
- If the same module is imported into multiple other modules, its code is executed only once, upon the first import. Then its exports are given to all further importers
- The one-time evaluation has important consequences, that we should be aware of
```JavaScript
// alert.js
alert("Module is evaluated!");

// Import the same module from different files
// 1.js
import `./alert.js`; // Module is evaluated!

// 2.js
import `./alert.js`; // (shows nothing)
```

4. In a module, “this” is undefined
- In a module, top-level `this` is undefined
- Compare it to non-module scripts, where this is a global object

### reference
https://javascript.info/modules-intro#what-is-a-module

https://www.freecodecamp.org/news/javascript-modules-a-beginner-s-guide-783f7d7a5fcc/

https://www.typescriptlang.org/docs/handbook/2/modules.html

## Data Structer

### Array
- The most basic of all data structures, an array stores data in memory for later use
- Each array has a fixed number of cells decided on its creation, and each cell has a corresponding numeric index used to select its data

#### Advantage
1. Simple to create and use
2. Foundational building block for complex data structures

#### Disadvantage
1. Fixed size
2. Expensive to insert/delete or resequence values
3. Inefficient to sort

### Queues
<img src="https://camo.githubusercontent.com/a98486bae83b4a5c7efcc361d1b1440d471c4d0f874b014aab59a7374b0fddf9/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f352f35322f446174615f51756575652e737667" width = "600" height = "300" alt="JavaScript Engine" align=center /> 

- Queues are conceptually similar to stacks; both are sequential structures, but queues process elements in the order they were entered rather than the most recent element
- As a result, queues can be thought of as a FIFO (First In, First Out) version of stacks. These are helpful as a buffer for requests, storing each request in the order it was received until it can be processed
- For a visual, consider a single-lane tunnel: the first car to enter is the first car to exit. If other cars should wish to exit, but the first stops, all cars will have to wait for the first to exit before they can proceed

#### Advantage
1. Dynamic size
2. Orders data in the order it was received
3. Low runtime


#### Disadvantage
1. Can only retrieve the oldest element


### Linked List

<img src="https://camo.githubusercontent.com/731cd7c008dc159992195657c43871fa83529df498c2bd31babb4cfbac2d9e93/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f362f36642f53696e676c792d6c696e6b65642d6c6973742e737667" width = "300" height = "100" alt="JavaScript Engine" align=center /> 

- Linked lists are a data structure which, unlike the previous three, does not use physical placement of data in memory
- This means that, rather than indexes or positions, linked lists use a referencing system: elements are stored in nodes that contain a pointer to the next node, repeating until all nodes are linked

#### Advantage
1. Efficient insertion and removal of new elements
2. Less complex than restructuring an array


#### Disadvantage
1. Uses more memory than arrays
2. Inefficient to retrieve a specific element
3. Inefficient to traverse the list backward

### Trees
<img src="https://www.educative.io/api/page/6094484883374080/image/download/4860454879887360" width = "600" height = "300" alt="JavaScript Engine" align=center /> 

- Trees are another relation-based data structure, which specialize in representing hierarchical structures. Like a linked list, nodes contain both elements of data and pointers marking its relation to immediate nodes
- This type of tree is defined by four strict rules
1. The left subtree contains only nodes with elements lesser than the root
2. The right subtree contains only nodes with elements greater than the root
3. Left and right subtrees must also be a binary search tree. They must follow the above rules with the “root” of their tree
4. There can be no duplicate nodes, i.e. no two nodes can have the same value

#### Advantage
1. Ideal for storing hierarchical relationships
2. Dynamic size
3. Quick at insert and delete operations
4. In a binary search tree, inserted nodes are sequenced immediately
5. Binary search trees are efficient at searches; length is only O(height)O(height)

#### Disadvantage
1. Slow to rearrange nodes
2. Child nodes hold no information about their parent node
3. Binary search trees are not as fast as the more complicated hash table
4. Binary search trees can degenerate into linear search (scanning all elements) if not implemented with balanced subtrees

### Hash Tables (Map)
<img src="https://www.educative.io/api/page/6094484883374080/image/download/6745911163092992" width = "600" height = "300" alt="JavaScript Engine" align=center /> 

- Hash tables are a complex data structure capable of storing large amounts of information and retrieving specific elements efficiently. This data structure relies on the concept of key/value pairs, where the “key” is a searched string and the “value” is the data paired with that key

#### Advantage
1. Key can be in any form, while array’s indices must be integers
2. Highly efficient search function
3. Constant number of operations for each search
4. Constant cost for insertion or deletion operations 

#### Disadvantage
1. Collisions: an error caused when two keys convert to the same hash code or two hash codes point to the same value
2. These errors can be common and often require an overhaul of the hash function

### Reference
https://github.com/trekhleb/javascript-algorithms

https://www.educative.io/blog/javascript-data-structures#array

https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/

## Library
- A JavaScript library is a library of pre-written JavaScript code that allows for easier development of JavaScript-based applications
- The key difference between JavaScript libraries and frameworks is that libraries consist of functions that an application can call to perform a task, while a framework defines how a developer designs an application

### The list of libraries
1. `D3.js`
- Many modern websites are data driven
- The Data Driven Documents, or D3.js, library is unique in that it puts the data first

2.  jQuery
- jQuery has earned its long-running status as the reigning ruler of the webpage
- Unlike other libraries, jQuery isn’t a complete solution

3. Parsley
- Form validation is an essential task. Because data is now so often analyzed by machines, clean data is more essential than ever. Cleaning the data after the fact is time consuming and never as accurate as getting the user to provide correct information in the first place
- Parsley provides more form-validation techniques than just about any other JavaScript library. You choose the level of validation you need, but they can become quite complex

4.  QUnit
- QUnit is one of several unit-testing libraries available for JavaScript. Though some might consider it a bit dated, it’s relatively comprehensive and stands out with great community support and a short learning curve. The QUnit site provides a wealth of get-started information, including a complete tutorial on unit testing


5. React
- React provides the view portion. It doesn’t assume anything about the underlying technology stack that you’re using to model or control the data. All React is interested in is displaying the data on screen. With this in mind, it doesn’t rely on the browser Document Object Model (DOM), but instead uses a light virtual DOM that displays the information quickly

### References
https://en.wikipedia.org/wiki/JavaScript_library

https://en.wikipedia.org/wiki/List_of_JavaScript_libraries

https://newrelic.com/blog/best-practices/best-javascript-libraries-frameworks

[W3School](https://www.w3schools.com/js/js_jquery_selectors.asp)

## Asynchronous Programming

### Callbacks
- Using a callback, you could call the calculator function (`myCalculator`) with a callback, and let the calculator function run the callback after the calculation is finished

```JavaScript
function myDisplayer(some) {
  document.getElementById("demo").innerHTML = some;
}

function myCalculator(num1, num2, myCallback) {
  let sum = num1 + num2;
  myCallback(sum);
}

myCalculator(5, 5, myDisplayer);
```
- In the example above, `myDisplayer` is the name of a function
- It is passed to `myCalculator()` as an argument

### Asynchronous
#### Waiting for a Timeout
- When using the JavaScript function `setTimeout()`, you can specify a callback function to be executed on time-out
```JavaScript
setTimeout(myFunction, 3000);

function myFunction() {
  document.getElementById("demo").innerHTML = "I love You !!";
}
```
- In the example above, `myFunction` is used as a callback
- The function (the function name) is passed to `setTimeout()` as an argument
- 3000 is the number of milliseconds before time-out, so `myFunction()` will be called after 3 seconds

#### Waiting for Intervals
- When using the JavaScript function `setInterval()`, you can specify a callback function to be executed for each interval
```JavaScript
setInterval(myFunction, 1000);

function myFunction() {
  let d = new Date();
  document.getElementById("demo").innerHTML=
  d.getHours() + ":" +
  d.getMinutes() + ":" +
  d.getSeconds();
}
```
- In the example above, `myFunction` is used as a callback
- The function (the function name) is passed to `setInterval()` as an argument
- 1000 is the number of milliseconds between intervals, so `myFunction()` will be called every second

### Async Syntax
- The keyword `async` before a function makes the function return a promise
```JavaScript
async function myFunction() {
  return "Hello";
}
```
- Here is how to use the Promise
```JavaScript
myFunction().then(
  function(value) { /* code if successful */ },
  function(error) { /* code if some error */ }
);
```

```JavaScript
async function myFunction() {
  return "Hello";
}
myFunction().then(
  function(value) {myDisplayer(value);},
  function(error) {myDisplayer(error);}
);
```

### Await Syntax
- The keyword `await` before a function makes the function wait for a promise
- The `await` keyword can only be used inside an `async` function
```JavaScript
async function myDisplay() {
  let myPromise = new Promise(function(resolve, reject) {
    resolve("I love You !!");
  });
  document.getElementById("demo").innerHTML = await myPromise;
}

myDisplay();
```

### reference
[W3School](https://www.w3schools.com/js/js_callback.asp)

[node.js](https://nodejs.org/en/about/)

# Supported Paradigms
- JavaScript programs tend to make heavy use of passing functions around so they are called functional languages despite having variables and many imperative constructs.

## functional programming
- Functional programming follows a simple principle: programs are built mostly with a handful of very small, very reusable, very predictable pure functions. Pure function will always return the same output regardless of the number of times the function is called, can be safely applied with no side-effects.

### Advantage
1. There are no commands, only side-effect free expressions
2. Code is much shorter, less error-prone, and much easier to prove correct
3. There is more inherent parallelism, so good compilers can produce faster code
4. The ability to change implementation without impacting the rest of the program
5. The ability to move code around freely between files, modules, projects

### Disadvantage
1. Low performance
2. Writing programs is a daunting task
3. Low readability of the code


## prototype-based object-oriented programming
- When it comes to inheritance, JavaScript supports it in a process of reusing existing objects via delegation that serve as prototypes, also known as prototypal inheritance.
- Each object has a private property which holds a link to another object called its prototype. That prototype object has a prototype of its own, and so on until an object is reached with null as its prototype. By definition, null has no prototype, and acts as the final link in this `prototype chain`.
- Objects are mutable in JavaScript, so we can augment the new instances, giving them new fields and methods. These can then act as prototypes for even newer objects. We don’t need classes to make lots of similar objects, objects inherit from objects.

### Advangtage
1. Relation with Real world entities; 
2. Code reusability; 
3. Abstraction or data hiding

### Disadvantage
1. Data protection
2. Not suitable for all types of problems
3. Slow Speed

## event-driven programming
- Event-driven programming is a programming paradigm in which the flow of the program is determined by events such as user actions (mouse clicks, key presses), sensor outputs, or messages from other programs or threads.
- In an event-driven application, there is generally a main loop that listens for events, and then triggers a callback function when one of those events is detected.
- Event-driven programs can be written in any programming language, although the task is easier in languages that provide high-level abstractions, such as await and closures.
- JavaScript language itself doesn’t support I/O but relied on host environments. To coordinate events, user interaction, scripts, rendering, networking, and so forth, host environments must use event loop.

### Advantage

1. Flexibility
2. Simplicity of Programing
3. Allows for more interactive programs

### Disadvantage
1. Less logical and obvious
2. Complex
3. Difficult to find errors

## reference

https://ageek.dev/js-paradigms

# Under the Hood

### JavaScript Engine
This is the main character that we are gonna explore more and is responsible for making the computer understand what we write as a JS code. A JavaScript Engine is the one which takes in our code and converts it into a machine-readable language. It does more of a translator work, it simply translates our JS code to a language which a computer can understand. Without a JS Engine, the code you write is simply gibberish to a computer. And this is not only specific to JS, but every other programming language will also have an engine to make that gibberish meaningful to a computer.

## Inside the JavaScript Engine

<img src="https://miro.medium.com/max/1400/1*t90aAbr94kX-jIon-JfOSg.jpeg" width = "600" height = "300" alt="JavaScript Engine" align=center /> 

- The code that we input will pass through the following stages
1. Parser
2. AST
3. Interpreter produces ByteCode
4. Profiler
5. The compiler produces Optimized Code

### JavaScript an interpreted language
JavaScript is an interpreted language, but not completely a yes. It was once during the early stages of JavaScript when Brendan Eich first created the JavaScript Engine ‘SpiderMonkey’. And the engine had an interpreter to tell the browser what to do. But now, we just don’t have interpreters alone, we have compilers. And our code is not only interpreted but also compiled for optimization. So technically, it all depends on the implementation.


## reference
https://blog.bitsrc.io/javascript-under-the-hood-632ccae06b27
https://codeburst.io/javascript-under-the-hood-pt-1-the-global-environment-332c8494413c

# The advantage and disadvantage of JavaScript
## Advantage
1. Speed: Client-side JavaScript is very fast because it can be run immediately within the client-side browser. Unless outside resources are required, JavaScript is unhindered by network calls to a backend server
2. Simplicity: JavaScript is relatively simple to learn and implement
3. Popularity: JavaScript is used everywhere on the web
4. Interoperability: JavaScript plays nicely with other languages and can be used in a huge variety of applications
5. Server Load: Being client-side reduces the demand on the website server
6. Gives the ability to create rich interfaces

## Disadvantage
1. Client-Side Security: Because the code executes on the users’ computer, in some cases it can be exploited for malicious purposes. This is one reason some people choose to disable Javascript
2. Browser Support: JavaScript is sometimes interpreted differently by different browsers. This makes it somewhat difficult to write cross-browser code

## Compare with python
- The key different are:
1. JavaScript has no concept of mutable and immutable but Python has mutable and immutable data types
2. JavaScript should be encoded as UTF-16 as it does not offer any built-in support for manipulating raw bytes, whereas Python source code is ASCII by default unless you are specifying any encoding format
3. JavaScript uses curly brackets whereas Python language uses indentation
4. JavaScript objects have properties that can be composed of underlying attributes which let you define a property, and in Python programming language, getter and setter functions are used to defining an attribute
5. JavaScript helps you to build a website or native application whereas Python is for tasks related to data analytics, machine learning, and math-intensive operations

## Compare with Java
1. Java is compiled to a bytecode that is an intermediate form to be run by a JIT compiler. JavaScript was only interpreted at one time but is now often run through a JIT compiler
2. Java is statically typed, while JavaScript is dynamically typed
3. Java is strongly typed, while JavaScript isn’t
4. Java is designed to support large applications with a robust namespace. JavaScript doesn’t offer it directly, so programmers have synthesized it
5. Java once ran in browsers and servers but is largely limited to servers today. JavaScript once ran only in browsers but is now increasingly used on the server side too
6. Both Java and JavaScript support many other languages. Cross-compilers convert many languages to run on Java’s JVM or JavaScript engines
7. Java 8 now includes a mechanism for embedding JavaScript so Java can leverage several of JavaScript's benefits
8. Java gives the programming explicit control over threading. JavaScript hides much of this with its call-and-response function structure


