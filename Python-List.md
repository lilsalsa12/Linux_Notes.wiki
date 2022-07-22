# Introduction
# Lists
* List is a collection which is ordered and changeable
* allows duplicate members
* connection of abritrary objects
values can be any data type such as (int, float, str)
## Creating a List
* Specify a list variable with the subscript operator[]
### Syntax
* to create a list 
` [value1, value2,...]`
* to access an element
` listReference[index]]`
<img width="416" alt="Screen Shot 2022-07-18 at 9 21 09 PM" src="https://user-images.githubusercontent.com/85648061/179664277-fa960024-e11e-4056-80cf-5ec086d17ff4.png">
## Accessing List Elements 
* a list is a sequence of elements, each of which has an integer position or index
* to access a list element, you specify which index you want to use. That is done with the subscript operator in the same way that you access individual characters in a string
<img width="380" alt="Screen Shot 2022-07-18 at 9 24 47 PM" src="https://user-images.githubusercontent.com/85648061/179664686-e823f682-6717-4f48-87ae-1dc41ff5c829.png">
* there is a difference when creating a list/accessing a list
<img width="834" alt="Screen Shot 2022-07-18 at 9 25 43 PM" src="https://user-images.githubusercontent.com/85648061/179664760-5a50efb1-0a61-4994-933a-cee2518c921f.png">
## Out of Range Errors
* most common error in using lists is accessing a non-existent element
* if your program accesses a list through an out-of-range index, the program will generate an exception at runtime
# Determining List Length
* you can use the len() function to obtain the length of the list
`numElements = len(values)`
## Using the Square Brackets
2 times:
* when the square bracket immediately follow a variable name, they are treated as the subscript operator:
`values[4]`
* when the square brackets follow an "=" they create a list:
` values = [4]
## Loop Over the Index Values

<img width="436" alt="Screen Shot 2022-07-18 at 9 43 02 PM" src="https://user-images.githubusercontent.com/85648061/179666680-2b1c464f-68b7-4081-8a56-614c5656e877.png">

## Copying Lists
* list variables do not themselves hold list elements
* they hold a reference to the actual list
* if you copy the reference, you get another reference to the same list
## Lists vs. Strings
* Both lists and strings are **sequences**, and the [] operator is used to access an element in any sequence
* There are two differences between lists and strings
* lists can hold values of any type whereas strings are a sequence of characters
*strings are immutable (you cant change the character sequence) while lists are mutable
## Finding an Element
* if you simply want to know whether an element is present in a list, use the un operator
<img width="247" alt="Screen Shot 2022-07-21 at 5 01 38 PM" src="https://user-images.githubusercontent.com/85648061/180334656-0e403ded-08fa-42da-98f6-3fe8d42b4ef2.png">
* Often you want to know the position at which an element occurs and the index() method yields the index of the first match
<img width="425" alt="Screen Shot 2022-07-21 at 5 02 12 PM" src="https://user-images.githubusercontent.com/85648061/180334715-4b705491-907f-4af3-97f2-4391d5058408.png">
## Removing Element
* the pop() method removes the element at a given position
## Concatenation
* the concatenation of two lists is a new list that contains the elements of the first list, followed by the elements of the second
<img width="326" alt="Screen Shot 2022-07-21 at 5 04 28 PM" src="https://user-images.githubusercontent.com/85648061/180334968-25d29cd3-a536-4aa2-a3f5-9bdbe56ae0c0.png">
* two lists can be concatenated by using the plus(+) operator:
<img width="425" alt="Screen Shot 2022-07-21 at 5 04 59 PM" src="https://user-images.githubusercontent.com/85648061/180335015-543a2b3f-5838-4c02-9eb2-c60bce1a21b1.png">
## Replication
* as with string replication of two lists is a new list that contains the elements of the first list, followed by the elements of the second
` monthInQuarter = [1,2,3] * 4`
* results = [1,2,3,1,2,3,1,2,3,1,2,3]
* the integer specifies how many copies of the list should be concatenated
## Sum, Maximum, and Minimum
* if you have a list of numbers, the sum() function yields the sum of all values in the list 
` sum([1,4,9,16])`
* for the list of numbers of strings, the max() and min() functions return the largest and smaller values
## Equality/ Inequality Testing
* you can use the == operator to compare whether two lists have the same elements, in the same order
<img width="343" alt="Screen Shot 2022-07-21 at 5 13 21 PM" src="https://user-images.githubusercontent.com/85648061/180335693-e701584d-1c53-4a3c-9c9d-5db2e71ee0ef.png">
* the opposite of == is !=
<img width="290" alt="Screen Shot 2022-07-21 at 5 14 05 PM" src="https://user-images.githubusercontent.com/85648061/180335762-9a8c9587-1fbf-4cf0-9afe-6fc759a3a4ea.png">
## Sorting
* the sort() method sorts a list of numbers or strings
<img width="346" alt="Screen Shot 2022-07-21 at 5 15 49 PM" src="https://user-images.githubusercontent.com/85648061/180335909-c39b30cb-4252-4e56-b800-173673036393.png">
## Common List Functions
<img width="457" alt="Screen Shot 2022-07-21 at 5 16 06 PM" src="https://user-images.githubusercontent.com/85648061/180335934-144f209b-0c7e-4f6e-a5ec-eb06a238cbc0.png">

<img width="452" alt="Screen Shot 2022-07-21 at 5 16 24 PM" src="https://user-images.githubusercontent.com/85648061/180335956-de72505f-e2f5-43e0-b5b4-d72519616ad1.png">




