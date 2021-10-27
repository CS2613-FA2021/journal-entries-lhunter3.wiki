# Introduction

This journal entry is organized as seen bellow:
* Values, Types, and Operators
* Functions
* Objects, Arrays, and Classes 
* Anonymous Functions
* Modules 
* Asynchronous Programming 
* HTTP Requests  
* Unit Testing with Jest 
* Under the Hood  
* Java Vs JavaScript

## Variables, Types, and Operators
JavaScript and Java have the same operators. Like Java, you will need to declare a variable before using it. However you do not need to specify its data type. The three ways to [declare a variable](https://www.w3schools.com/js/js_variables.asp)  in JS are ⬇️ 


|RULES| var | let | const| 
|--- | --- | --- | ---- |
|Can be redeclared|✔️|❌|❌|
|Can be reassigned|✔️|✔️|❌|
|Declared without value|✔️|❌|❌|
|Accessed outside of block|✔️|❌|❌|

Examples 👇 
```JavaScript
var name = "Lucas";
var student = True, yearOfStudy = "Third" //Note that you can declare multiple variables in one statement
let x = "banana"
const gravity = 9.807;
{
let x = "orange" 
//x = orange
}
//x = banana


```

## Functions
Functions are a fundamental part of programming and can be used in a handfull of ways to implement different programming paradigms. They can be known as functions, methods or procedures. However, in JavaScript we call them Functions! Creating a function in JavaScript is similar to Java and Python! In order to create one, you must first use the `function` keyword followed by the name of the function. Then you can input your parameters within the parenthesis. 


```JavaScript
function getName(name){
return name;
}
```




## Objects
<img align="right" src="https://i.pinimg.com/originals/58/d2/fa/58d2fa05030ec858fd8e30158f59fd11.gif" width="120" height="100" />

Objects are a critical part of Object Oriented Programming. Creating objects in JavaScript is similar to creating objects in Java.

```JavaScript
function Car(manufacturer, model, price, km){
this.manufacturer = manufacturer;
this.model = model;
this.price = price;
this.km = km
}
```
To initialize an object in JavaScript you use the `new` keyword like you would in Java!
`const mycar = new Car("volkswagen","jetta","NaN",198000);`

❗ JavaScript offers a unique way to create objects! [Prototypes ](https://www.w3schools.com/js/js_object_prototypes.asp)can be used in a similar fashion as classes are used to make objects. The main difference between prototypes and class objects is that all prototype objects will inherit properties and methods from a prototype. Prototypes also allow you to add new methods to object constructors 
```JavaScript
function Car(manufacturer, model, price, km) {
 this.manufacturer = manufacturer;
this.model = model;
this.price = price;
this.km = km
}

Car.prototype.toString= function() {
  return this.manufacturer + " " + this.model + " $" + this.price + " " this.km;
};
```
## Classes 
Creating a class in JavaScript is simple. Just use the `class` keyword followed by the `className`. You will then be able to initialize values using a `constructor`. 

```JavaScript
class ParkingLot{
constructor(name){
this.name = name;
this.capacity = 0;
this.parkList = [];
}

addCar(car){
this.parkList.append(car);
this.capacity += 1;
}
}
```
⚠️NOTE⚠️: You do not need to write `function` when creating functions within a class.



## Anonymous Functions
In JavaScript you are able to define a function using an expression. We can store the expression in a variable. This is known as a [anonymous functions](https://www.javascripttutorial.net/javascript-anonymous-functions/) (a function with no name!). Anonymous Functions/Lambda functions are often used with functional programming since its paradigm is math based. 

```JavaScript

const add = function(x,y){return x+z};
let a = add(5,5);
```

## Modules

Unlike Java, Importing modules in JavaScript can be a little tricky. If the file we wish to import is created locally we must first export it. A statement like: `module.exports = name;` can be included at the end of a file to export a module.
Once the file is exported we can import it using the file location as parameter. `var import = require('./name');` If a module is not created locally (eg. XMLHttpRequest) we can simply import it using the module name `var xml = require('XMLHttpRequest');`



## Asynchronous Programming

#### What is [Asynchronous Programming](https://www.bmc.com/blogs/asynchronous-programming/#:~:text=Asynchronous%20programming%20allows%20a%20user,thus%20enhancing%20the%20user%20experience.&text=Here's%20an%20example%3A%20Data%20may,to%20submit%20to%20a%20database.&text=The%20user%20can%20continue%20in,app%20while%20the%20photo%20loads.)?
Performing multiple tasks at once, without affecting the main program flow. 

#### Why use Asynchronous models?
Asynchronous models allow programs to move onto other task when others aren't completed. Asnyc models can help with user experience in a application because wait times will be cut down. Therefore a happier user.😃 JavaScript's great implementation of Asynchronous programming is one of the reasons that many people choose to use this language when performing web development. Asynchronous implementations go hand and hand with Event Driven Paradigms. 

#### Implementing Async in JavaScript!
Declare an asynchronous function with `async` keyword. Within this function you can use the `await` keyword. This will allow us to wait for a "Promise" to be fulfilled.

#### What is a Promise?

> "A [Promise](https://www.w3schools.com/js/js_promise.asp) is a JavaScript object that links producing code and consuming code."


A promise can be pending,fulfilled or rejected. Our program will act accordingly depending on the status of our promise.

Lets see how we can implement `Async`, `await` and `Promise` in JavaScript! 👇 

```JavaScript

async function name(){
  name = "lucas";
  return Promise.resolve(name);
}

async function asyncExample(){
  
  promise = name();

  await Promise.all(promise).then(            
    responses => {
      firstname = responses
      }
      console.log(firstname)
    }
  )

}
```

## HTTP Requests
We can use XMLHttpRequests to access information from the web! This library is often used for Event Driven programs! XMLHttpRequests accesses databases using APIS and EventListenners. To first use this package we must install it since it is not installed automatically with Node.js
 
⚠️Install XMLHttpRequests: `npm install xhr2` 

🛸 Importing a XMLHttpRequests: `var XMLHttpRequest = require("xmlhttprequest").XMLHttpRequest;`

🆕 Creating a new instance: `const xhr = new XMLHttpRequest();`

How to Use HTTP Requests: Find a API, code snippets will be available to copy on said websites. These API's will often require an ApiKey in order to access there databases. 

XMLHttpRequests CheckList:
- [x] Downloading Package
- [x] Import Package
- [x] Creating new Instance
- [ ] Ready to use ✔️ 

## Unit Testing with Jest

#### What is Jest?
[Jest](https://www.valentinog.com/blog/jest/) is a JavaScript Library used for creating, running and structuring tests!.
How to setup Jest:
First you will need to install Jest Library. To do this you will need to use the following command: `npm i jest--save-dev` Once Jest is installed you will need to configure your package file. 
```json
  "scripts": {
    "test": "jest"
  }
```
Once these steps are completed you will be able to use Jest!

How to use Jest: 
1. Import your module
```JavaScript
const math = require('./math');
```
2. Create test: 
 ```JavaScript 
test('7 + 3 = 10', () => {
  expect(math.sum(7, 3)).toBe(10);
});
```

3. Test 😃 


## Under the Hood ⚙️ 

Unlike Java, we do not need to compile the program before it is executed. That is because it has no compilation step! Instead, an interpreter reads over the code, interprets and runs it. This is the main difference between Java and JavaScript. Java requires compilation while JS does not. Because of this, JavaScript has become very popular because it can run in any browser "out of the box".

## Java Vs JavaScript


| Java| JavaScript|  
| --- | --- |
| Compiler | Interpreted |
| back-end development | web development |
| Requires JDK | Requires Node.js|

#### Personal Opinion --- what's my favorite? 😎 

After practicing with both programming languages. I would chose to program in JavaScript rather then Java. A large factor in this decision is my interest in web development. I found that programming in JavaScript "just made sense". It was so useful and time efficient to do be able to run code without compiling. If I had to learn a language first I would still say Java because it's familiarity to JavaScript is probably a good reason in enjoyed using it so much.
 
