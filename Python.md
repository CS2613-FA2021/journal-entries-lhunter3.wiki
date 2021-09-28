# Introduction
This journal entry is organized as seen bellow:

* Data Types
* Fundamental Data Structures
* Control flow
* Exception handling
* Functions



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
			for x in y:
				print("this is a nested for loop")
		elif:
			print("You dont like oranges!?")
		break 		#breaks from the while loop
