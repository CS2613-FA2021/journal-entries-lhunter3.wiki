# Introduction

This journal entry is organized as seen bellow:

* Comments, Variables, Conditionals, and Functions
* Anonymous functions and Lambda
* Pairs
* Lists
* Looping
* Recursion
* Packages
* Command Line Tools
* XML Parsing

## Comments, Variables, Conditionals, and Functions
### Comments
Racket is very different then any other language I have worked with, however it does have a few similarities. For starters, you can use semicolons `;` to insert a comment  in your file. This is the same as LC3 Assembly language. Blocks comments are create with `#/` and closed with `/#`. Now that I understand how to make comments I can further my understandings of the language. 

### Variables
You are able to create numbers value without specifying it's type eg: `100`. Racket knows that that value is an Integer without us adding a prefix like `int`. This is familiar to me as python has a similar feature. With Boolean values, you will need to use `#` followed by `t` or `f`. Characters values use `#\` as prefix followed by the character. String values simply use quotations `"string"`.

Now that we understand Rackets datatypes, we might wonder, how do we assign variables?
You are able to create a variable using `define`. 

Some examples ⬇️ 
```Racket
(define intVariable 5) ; intVariable = 5
(define stringVar "Hi this is a string") ; stringVar = "Hi this is a string"
(define boolVar #t) ; boolVar = true
```

You are also able to assign variables using `let` or `letrec` 

### Conditionals

Like other languages Racket uses conditionals. These are conditions that must/must not be met in order to execute a section of code. Conditions in Racket  remind me a lot of Assembly code. If statements look like `(if booleanValue (code executed when true) (code executed when false))`. If we have multiple conditions it is much better to use this method.

Some examples ⬇️ 
```Racket
(cond
 [condition1)
    "condition1tru" ;return when condition1 is true
    (+ 1 1)]        ;return when condition1 is false
 [condition2 "condition2"]
 [else '(1 2 3 4 5)])
```

Condition branches support [any number of conditions](https://beautifulracket.com/explainer/booleans-and-conditionals.html). Each branch uses the `(condition true false)` formula. (Like seen above for if statements)
### Functions
Functions are a fundamental part of programming, especially in Racket! This language shines when it comes to functional programming! Creating a function is similar to declaring a variable. The general idea for for declaring a function is `(define (function-name param1 param2))` 

Some examples ⬇️ 
```Racket
(define (response text)
 "my name is Lucas" ;  This  "response" function takes in a parameter called text and will execute "my name is Lucas". 
)  
```
⚠️ ❗  NOTE: Racket has no return statement. Instead it returns the last value executed. ❗ ⚠️

. Calling a function will look something like this `(function val1 val2 etc...)`

Some examples ⬇️ 
```Racket 
(+ 5 5) ; 5+5 = 10 ; Calling the "+" function with param 5 5.. will add 5 5 => 10
(/ 5 5) ; 5/5 = 0
(string-append "Lucas " "Hunter") ; Hunter will be appended to Lucas... -> "Lucas Hunter"
``` 


