# Introduction

This journal entry is organized as seen bellow:

* Comments, Variables, Conditionals, and Functions
* Anonymous functions and Lambda
* Pairs
* Lists
* Looping
* Recursion
* Packages
* XML Parsing
* Under the Hood
* Personal Opinion

## Comments, Variables, Conditionals, and Functions
### Comments 💬 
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
⚠️ ❗ Racket has no return statement. Instead it returns the last value executed. ❗ ⚠️

Calling a function will look something like this `(function val1 val2 etc...)`

Some examples ⬇️ 
```Racket 
(+ 5 5) ; 5+5 = 10 ; Calling the "+" function with param 5 5.. will add 5 5 => 10
(/ 5 5) ; 5/5 = 0
(string-append "Lucas " "Hunter") ; Hunter will be appended to Lucas... -> "Lucas Hunter"
``` 
## Anonymous functions and Lambda
[Anonymous functions](https://docs.racket-lang.org/plait/lambda-tutorial.html) in racket hold the same principals as lambda in any other language. However, the syntax is a little bit different. Sometimes defining a whole function is not necessary, this is where lambda comes in to play. In Racket creating a anonymous function will look something like  `(lambda (number) (- number 9))`. Lambda becomes extremely useful when paired with other functions such as map, filter, etc.

## Pairs 
A pair in racket is a data type that holds a pair of values. `(1 . 2)`. Similarly to Python's tuples, pairs are immutable. This means they cant be changed after they have been declared. Declaring a pair can look like this `(cons 1 2)`. To retrieve elements from a pair you use `car` for the first and `cdr` to retreive the second element.

## Lists
Lists are a sequence of values, similar to arrays in java and lists in python. In racket, single list can contain multiple different data types.  Unlike pairs, list are mutable. Because of this, numerous functions consume or generate lists. A list in racket will look like this. `('a' 'b' 'c')` Notice that this is a list of three characters. Unlike other languages, lists do not have a separator. To create a list in Racket you can use `'(1 2 3)` or `(list 1 2 3)`. It is important to know that lists can be nested!

⚠️ ❗ `(empty?)` is a function used to determine if a list is empty! Will become useful to understand when we talk about recursion. ❗ ⚠️

## Loops 🔁
Racket uses `for` loops. For loops take an iterator and a sequence as parameters. Within the loop you have your code. A for loop can have multiple iterators but will terminate once one has reached the end of its sequence. A `for` loop does not return a value, therefore if we define a variable to loop through a list and apply a condition the variable will remain undefined. If we wish to return a result to a variable we will use the `for/list` function. To break a loop you can use `#:break (condition)` This will terminate the loop once a condition has been reached.


[Some examples](https://beautifulracket.com/explainer/loops.html) ⬇️ 
```Racket
(for ([i (list 1 2 3)]) ; iterator binding
  (println i)) 

(for ([i (list 1 2 3)]
      [j (list 1 2)])
  (println (list i j)))

```

## Recursion 
Recursion is when a function calls itself. This is useful when functional programming since we are not aloud to use loops. There are two main steps to apply when using recursion. The first step is defining the base case (eg. end of list, n = 1). Our function terminate once the condition has been reached. The second step is applying a recursive call. (calling the function)

[Some examples](https://beautifulracket.com/explainer/recursion.html) ⬇️
```Racket
define (factorial n)
  (if (= n 1)                               ;BASE CASE
      1
      (* n (factorial (- n 1)))))           ;RECURSIVE CALL

(factorial 20) ; 2432902008176640000
```

## Packages 📦 
A package is a set of libraries. Installing a package to your local machine will look like : `raco pkg install ‹pkg-name›` When a package is installed you must import it in your file using `require`. This reminds me a lot of pythons implementation of importing.

## XML Parsing
When working with xml files you will need to import these packages.

```Racket
(require xml)
(require xml/path)
(require rackunit)
(require racket/string)
(require explorer)
```

First you must install and import the required packages. After, you can start by converting your XML file to an object. This X-expr object will be used to gather and modify data. 

Converting XML File to X-expr ⬇️ 
```Racket 
(define (load-xexpr path)
 (define cleaner (eliminate-whitespace '(property) not))
 (xml->xexpr (cleaner (document-element (read-xml/document (open-input-file path))))))

(define xexprObj (load-xepr "xmlfilename.xml"))
```
Once the file has been loaded into an object, you will be able to search for data within paths. To do this you will make use to the xml/path package. Lets say we want to gather some data held within a class of the XML file. We can use `(se-path*/list path xexprObj)` function to return a list of values found at the specified path. Now we have a list of useable data!

## Under the Hood ⚙️ 
In Racket every code expression is compiled to a internal bytecode format. This compilation happens automatically. Once our code is translated into bytecode, the bytecode compiler applies standard optimizations. Once optimized the code will be further compiled with the just-in-time compiler. This process happens on the fly. Therefore, we do not need to compile our program at every excecution like in Java.

## My Opinion 💭 

I will go over the Pros and Cons of programming with Racket followed by my conclusion.

For starters, I really enjoyed how small the functions where. I also enjoyed the debug feature on DrRacket. I found myself using this tool often to debug my recursive functions. This tool allowed me to view the stack and to really see what was happening with my code during execution.

On the other hand, I did not enjoy the implementation of arithmetic `(+ 1 2)` I found this annoying. Moreover, I did not enjoy conditional statements. These where a headache for no reason. What happened to using `&&` `||` `!`? Instead racket developers decided to flex their knowledge of truth tables. I also did not enjoy the fact that functions do not have `return`.

In conclusion, I am happy to have learned racket. It has shown me how much better I enjoy Python. It has also taught me how to read the documentation for hours at a time since there's very limited available resources. I have learned that I will not be taking a job if Racket is required.