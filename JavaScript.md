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


## Variables, Types, and Operators
JavaScript and Java have the same operators. Like Java, you will need to declare a variable before using it. However you do not need to specify its data type. The three ways to [declare a variable](https://www.w3schools.com/js/js_variables.asp)  in JS are: 

| var | let | const| 
| --- | --- | ---- |
| Can be Redeclared ✔️| Cannot be Redeclared ❌ | Cannot be Redeclared ❌|
| Can be Reassigned ✔️| Can be Reassigned ✔️| Cannot be Reassigned ❌|
| Can be declared without value ✔️|Must be assigned a value when declared ✔️|Must be assigned a value when declared ✔️ |
| Accessed outside of block ✔️ | Cant be accessed outside of block ❌ |Cant be accessed outside of block ❌|

Examples ⬇️ 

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
Like Java and Python functions hold an important role. To declare a function in JS you must first use the "function" keyword followed by the name of the function.

```JavaScript
function getName(name){
return name;
}
```

Like Python you are also able to use lambda functions!

```JavaScript
const firstName = function(name){return name}
```


## Objects
<img src="https://i.pinimg.com/originals/58/d2/fa/58d2fa05030ec858fd8e30158f59fd11.gif" width="120" height="100" />


Creating objects in JavaScript is vey similar to creating objects in Java. 

```JavaScript
function Car(manufacturer, model, price, km){
this.manufacturer = manufacturer;
this.model = model;
this.price = price;
this.km = km
}
//To initialize a object you use "new"

const mycar = new Car("volkswagen","jetta","NaN",198000);
```

## Classes 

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
NOTE: You do not need to write "function" when creating functions within a class.

## Anonymous Functions
In JavaScript you are able to define a function using an expression. We can store the expression in a variable. This is known as a [anonymous functions](https://www.javascripttutorial.net/javascript-anonymous-functions/) (a function with no name!).

```JavaScript

const add = function(x,y){return x+z};
let a = add(5,5);
```

## Modules

Unlike Java, Importing modules in JavaScript can be a little tricky. We need to use the require() function.

```JavaScript
var import = require('module');
```
** Note it is important to include "./" before the module when using the require function if you have created and exported the module yourself.

In order to export a module you will need to add a line of code similar to this at the end of your file.
```JavaScript
module.exports = name;

```




