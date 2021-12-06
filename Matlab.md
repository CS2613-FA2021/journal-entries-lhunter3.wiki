# Introduction

This journal entry is organized as seen bellow:

* Loading data and Plotting
* Structures and Cell Arrays
* Data types
* Data type conversion
* Repercussions of no strict typing
* Shaping and indexing Arrays
* Looping
* Matrix Operations
* Functions and Function Handles
* Toolboxes
* Pre-allocation
* Basic Machine Learning
* Behind the Hood
* My Opinion

## Loading data and Plotting

In MATLAB there are a few ways to load data. You can use `readMatrix` and `readtable` depending on the data that you wish to input. Once data is loaded, you are able to plot it. There are a few different ways to plot graphs, you can specify the graph type or simply use `plot`. Plotting graphs in MatLab is very similar to plotting graphs in python. Python libraries such as Pandas, matplotlib.

Examples ⬇️ 

```MatLab
plot(x,y)
scatter(x,y)
bar(x,y)
pie(x,y)
```
## Structures and Cell Arrays

These data types are data containers. A structure array is a type of array that contains data fields, these data fields are accessed by name. Structures can play an important role in object oriented programming within MATALB. On the other hand, fields within a cell array are accessed with the help of numeric indexing.


Examples ⬇️
```MATLAB

%% Structure
person(1).id = 3293830;
persone(1).name = "Lucas";
person(1).sex = 'M';
% person(1).name will return "Lucas"

%% Cell
personCell(1,:) = {'3293830',"Lucas",'M'};
% percsonCell(1,2) will return "Lucas"

```

## Data Types

There are multiple data types in MATLAB. Like other languages, MATLAB supports numeric, character and string types. MATLAB also offers other data types such as Dates and Time , categorical arrays, tables, timetables, structures and cell array data types. 

## Data type conversion

MATLAB has [functions](https://www.mathworks.com/help/matlab/data-type-conversion.html) that we can use to convert data types. Numeric <-> string conversions, Hex <-> Binary conversions, DateTime <-> Numbers and text conversions and text in Table <-> Categorical array conversions are all possible with the help of these functions.

## Repercussions of no strict typing

A strictly typed language is a language that enforces typing on all data. For example Java is a strictly typed language since we need to specify the variables data type! We do not need to do this in MATLAB. Instead types are inferred, this offers a lot more flexibility. However, with flexibility also comes issues.

```MATLAB
number = 6;
string "6";
```

The expected result for number + string is 12. However it is very possible that the data types are not converted properly and we are left with the string 66 instead of an integer with the value of 12.

## Shaping and indexing Arrays

Lets create a 3x3 Array! You are able to change a matrices shape using the `reshape` function. This function takes a matrix, dim1, dim2 as parameters.

```MATLAB
A = [1 2 3; 
     4 5 6; 
     7 8 9]

B = reshape(A,1,9)
```
Indexing arrays is simular to indexing cell arrays. We must specify the row and column. If we want the element of the second row and third third column `A(3,2)` If we want all the elements from row 1 to 2 we can use `A(1:2,:)` this reminds me of python slicing.

## Looping

Creating a for loop in MATLAB is a little different than other languages. Instead of brackets you use the keyword `end`

Examples ⬇️

```MATLAB

for a = [2 3 4 7 10]
disp(a);
end

% Output: 
% 2 
% 3
% 4
% 7
% 10
```
## Matrix Operations

In MATLAB you are able to add, multiply, divide, substract, and transpose matrices. You are also able to find eigenvalues and singular values. 

Examples ⬇️ 

```MATLAB

A = [1 2 3; 4 5 6;  7 8 9] 
B = A`                     % B is transpose matrix A
C = A + B                  % ADD
D = B - A                  % SUBTRACT
E = C * D                  % MULTIPLY
F = D / E                  % DIVIDE
eig(A)                     % eigenvalues 
```

## Functions and Function Handles

### Functions 
Creating a function in MATLAB is also different than other languages I have worked with. To create a function you must first define that it is a `function` after you need to specify the name(s) of variables that are to be returned. Now you can define the function name followed by its parameters. Similar to for loops, you will need the keyword `end` at the end of a function.

A creating a function in MATLAB will look something like ⬇️  

```MATLAB
function sum = calcSum(a,b)
   sum = a + b;
end
```
Calling a function in MATLAB will look something like ⬇️  
```MATLAB
result = sum(2,2);
```
### Functions Handles

A function handle is a MATLAB data type that stores an association to a function. This allows you to call the function no mater its location. Function handles are often used when passing a function to another function, specifying callback functions and when calling local functions outside the main function.

Functions and function handles are both created in the same way. However they are called differently. When we call a function handle we can assign the function to a variable using `@` now we can use this variable as a function.

Calling a function handle in MATLAB will look something like ⬇️  

```MATLAB
var = @sum;
a = 5;
b = 5;
sum = variable(a,b)
% sum = 10
```

## Toolboxes

Toolboxes are similar to libraries. These toolboxes can include code, data, apps, examples, and documentation. Much like other languages, you are able to create you're own toolboxes and share them with others. Moreover you can use other peoples toolboxes. To do so you must install the packages within the MATLAB application.

## Pre-allocation 

Pre-allocation is the act of allocating memory before we need it. It is good practice to pre allocate memory and set it to 0. Once the memory has been pre allocated we continue normally. Pre allocating memory will result in faster running times.

[Example](https://www.mathworks.com/help/matlab/matlab_prog/preallocating-arrays.html) ⬇️ 

```MATLAB
tic
x = 0;
for k = 2:1000000
   x(k) = x(k-1) + 5;
end
toc

   % Elapsed time is 0.301528 seconds.

tic
x = zeros(1,1000000);
for k = 2:1000000
   x(k) = x(k-1) + 5;
end
toc

   % Elapsed time is 0.011938 seconds.
```

## Basic Machine Learning 🤖 

Machine learning is the study of computer algorithms that can improve automatically through experience and by the use of data. [(Wikipedia)](https://en.wikipedia.org/wiki/Machine_learning)The goal of basic machine learning is to build a model that makes predictions based on training data sets. Machine learning algorithms are often used when tasks are unfeasible to develop with a conventional algorithm. A good example of this would be a email filtering algorithm.


## Behind the Hood ⚙️ 
When a MATLAB program is executed, the JIT Compiler optimizes the code and translates it into machine level code. Because of this, we do not need to compile and link files like we would in java or c. Moreover, because MATLAB uses JIT Compiler we are able to re-use the compiled machine code. This means we can run a program multiple times without re compiling it at every execution.


## My Opinion 
I will go over the Pros and Cons of programming with MATLAB followed by my conclusion.

For starters, I really enjoyed how easy it was to import csv files into data structures. This reminded me a lot of the 'pandas' library that python offers. I also enjoyed how similar plotting was compared to the `matplotlib` library. These familiarities are part of the reason why I enjoyed MATLAB.

On the other hand, I did not enjoy the long loading times that came with this language.

In conclusion, I am happy to have learned MATLAB. However, I will most likely not be using it in the future since I am not a big fan of statistics and plotting graphs! Moreover, there are better alternatives. 
