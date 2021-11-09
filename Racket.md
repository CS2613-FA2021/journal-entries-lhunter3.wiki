# Introduction

This journal entry is organized as seen bellow:
* The basics (comments, datatypes)
• Values, definitions, and expressions
• Anonymous functions and Lambda
• Pairs
• Lists
• Looping
• Recursion
• Packages
• Command Line Tools
• XML Parsing

## The basics
Racket is very different then any other language I have with, however it does have a few similarities. For starters, you can use semicolons `;` before you add a comment. This is the same as LC3 Assembly language. Blocks comments are create with `#/` and closed with `/#`. Now that we understand how to make comments lets further our understandings of the language. a string you value

You are able to create numbers value without specifying it's type eg: `100`. Racket knows that that value is an Integer without us adding a prefix like `int`. This is familiar to me as python has a similar feature. With Boolean values, you will need to use `#` followed by `t` or `f`. Characters values use `#\` as prefix followed by the character. String values simply us `"string"`.

Now that we understand Rackets datatypes, we might wonder, how do we assign variables?
You are able to create a variable using `define`. 

Some examples ⬇️ 
```Racket
(define intVariable 5) ; intVariable = 5
(define stringVar "Hi this is a string") ; stringVar = "Hi this is a string"
(define boolVar #t) ; boolVar = true


``` 