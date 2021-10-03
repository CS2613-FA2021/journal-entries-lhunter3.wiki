# Introduction
This journal entry is organized as seen bellow:

* Data Types
* Fundamental Data Structures
* Control flow
* Exception handling
* Usefull Functions
* References


# Data Types
Like other programing languages, Python has multiple data types. Strings, integers, Boolean values... can all be utilized. When creating a variable you do not need to specify the data type.

	name = "This is a string! My name is Lucas"

It is important to know that strings are immutable data types.

# Fundamental Data Structures

## Lists
Lists are an ordered collection of data. The are able to hold multiple items of different data 	types. Unlike Strings, lists are mutable. This means that we can change their contents within a 	function. Moreover, you are able to nest lists within lists.


	mylist = [53,'car',3333456]
	print(mylist)
	[42,'apple,3333456]

Lists have many built in features. Some of the most usefull ones are concatenating lists together, appending items to a list, removing items from a list and finding the length of a list

Concatenate lists

	a = [1,2,3]
	b = [4,5,6]
	print(a+b)
	[1,2,3,4,5,6]


Append

	a = [1,2,3]
	a.append(4)
	print(a)
	[1,2,3,4]
	
Remove

	a = [1,2,3]
	a.pop(2) <-- '2' is Index number
	print(a)
	[1,2]

## Tuple

Is a convenient way to retune multiple values from one function.
	
	def sum_and_product(x, y):
	return (x + y),(x * y)

## Dictionary	

Assiciates values with keys. Dictionaries allow us too quickly retrieve values at a given key.


Assiciates values with keys. Dictionaries allow us too quickly retrieve values at a given key.

	dict = {'name':Lucas,'age':20}
	myname = dict['name']	# Lucas
	lucasAge = dict.get('Lucas',0) # 20
	dictKeys = dict.keys() # list of keys
	dictValues = dict.values() # list of values
	dictItems = dict.items() # list of (key, value) tuples

# Control Flow
Keep in mind indentations are **very** **important** in Python. When creating while loops, for loops & if statements it is very important to have proper indentation. Like lists. It is also **necessary** to have a ***:***  after the line of your loops and if/else statements. Loops and if statements can be nested. 
## Loops & If statements


	while(condition):	#while loop will iterate until condition is false			
		if (bestFruit == orange):
			print("oranges... yummy)
			for x in y: #will loop through y for every possible iteration
				print("this is a nested for loop")
		elif:
			print("You dont like oranges!?")
		break 		#breaks from the while loop

# Handling Exceptions
To handle exceptions you must use try except statements.

	try:
		open("filename.txt",'r')
		#dostuff
	except:
		print("unable to open file")

# Functions

## Creating a function

	def sum(num1,num2):
		print(num1+num2)

## Calling a function
When calling a function from another file you must first import it.

	from file import sum
		sum(1,2)

If you do not specify the function you must call it like this:

	import file
		file.sum(1,2)
## User Input
A function that is used from grabbing input. The input function will ask a user for a string of input. The function will return the string. 

	print(input("How old are you?: "))
	How old are you?: 20
	20
## Opening files 
Python has a built in file object that we can use to open files.

	f = open("file.txt", 'r)
	#do stuff
	f.close()
Note once we open a file we must remember to close it. If we do not close the file we will get an exception. To use this open function you must first specify the filename and then the mode. r(read),w(write),a(append),r+(read/write).
Opening a "File" object allows us to perform multiple tasks, such as reading contents of file by line, looping over file.

	for line in f:
		print(line)
# References
Think Python 2nd Edition. By Allen B. Downey
