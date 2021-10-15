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