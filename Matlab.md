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

These data types are data containers. A structure array is a type of array that contains data fields. These data fields are accessed by name. On the other hand, fields within a cell array are accessed with the help of numeric indexing.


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

A strictly typed language is a language that enforces typing on all data. For example Java is a strictly typed language since we need to specify the variables data type! We do not need to do this in MATLAB. Insead types are inferred, this offers a lot more flexibility. However, with flexibility also comes issues.

```MATLAB
number = 6;
string "6";
```

The expected result for number + string is 12. However it is very possible that the data types are not converted properly and we are left with the string 66 instead of an integer with the value of 12.

## Shaping and indexing Arrays

Lets create a 3x3 Array!

```MATLAB
A = [1 2 3; 
     4 5 6; 
     7 8 9]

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

## Matrix Operations

In MATLAB you are able to add, multiply, divide, and substract matrices. You are also able to transpose ma