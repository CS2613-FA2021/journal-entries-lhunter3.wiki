# Introduction

This journal entry is organized as seen bellow:

* Loading data and Plotting
* Structures and Cell Arrays
* Data types
* Data type conversion
* Repercussions of no strict typing
* Shaping and indexing Arrays
* Implicit vs explicit looping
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

A structure array is a type of array that contains data fields. These data fields are accessed by name.

Examples ⬇️
```MatLab
person(1).id = 3293830;
persone(1).name = "Lucas";
person(1).sex = 'M';

```

