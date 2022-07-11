# Function 
* is a set of programs you can use over and over again (str, print)
* is a sequence of instructions with a name
*EX: the round function contains instructions to round a floating-point value to a specified number of decimal places
* functions can receive multiple arguments or it is also possible to have functions with no arguments
* you _call_ a function in order to execute its instructions

` price = round(6.8275, 2) #sets results to 6.83`
> * By using the expression `round(6.8275, 2), your program _calls_the round function, asking to round 6.8275 to two decimal digits
## Function Return Values
* when the round function returns its results, the return value is stored in the variable 'price' statement
* the "output" that the round function computes is called **the return value**
* Functions return only one value
* the return value of a function is returned to the point in your program where the function was called
* Do not confuse returning a value wth producing program output which is produced when using a ` print () ` statement
## Implementing and Testing Functions
* a function to calculate the volume of a cube
> * what does it need to do its job?
> * What does it answer with?
* When writing ('defining') this function
> * pick a name for the function (cubeVolume)
> * declare a variable for each incoming argument (sideLength)(called parameter variables)
* Put all this info together along with the def keyword to form the first line of the function's definition
` def cubeVolume(sideLength): `
> * this line is called the header of the function
> * you defined function (cubeVolume) and then set parameters (sideLength)
> * first word lower case, second-word upper case

<img width="619" alt="Screen Shot 2022-07-10 at 9 07 31 PM" src="https://user-images.githubusercontent.com/85648061/178186971-4fc66f3d-d8d0-4f3d-8baf-a4145b92d347.png">

<img width="486" alt="Screen Shot 2022-07-10 at 9 07 50 PM" src="https://user-images.githubusercontent.com/85648061/178186993-1946b745-b9b9-4ebe-b741-0a4c848545d6.png">

# The ` main ` Function
* when defining and using functions, it is good programming practice to place all statements into functions and to specify one function at the starting point
* any legal name can be used for the starting point, but we chose 'main' since it is the required function name used by other common languages

<img width="473" alt="Screen Shot 2022-07-10 at 9 18 59 PM" src="https://user-images.githubusercontent.com/85648061/178187987-dc9ac188-a536-4df1-b64a-aeaee0b232d5.png">

## Example of Scope
<img width="338" alt="Screen Shot 2022-07-10 at 9 20 53 PM" src="https://user-images.githubusercontent.com/85648061/178188163-c904836b-4665-416e-ae22-740d8b7563f2.png">

* can use global variable that is used in all scopes
