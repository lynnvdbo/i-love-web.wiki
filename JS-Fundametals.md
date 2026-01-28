# Variables - Anatomy of variable declarations


<img width="745" height="404" alt="Scherm­afbeelding 2025-12-06 om 17 27 31" src="https://github.com/user-attachments/assets/e13ab6c4-649a-4b6f-8ce7-7601fc7c6fe2" />

**RECAP**
* let is a keyword that we use to create a new variable.
* It is then followed by the name of the variable.
* Then followed by the equal sign = which assigns it (or gives it a value)
* Then followed by the value of the variable.
* Make sure to give descriptive names for your variables.

# Variable operations

<img width="743" height="685" alt="Scherm­afbeelding 2
025-12-06 om 17 31 27" src="https://github.com/user-attachments/assets/a26fa600-f0a1-4afb-a4a2-2cf8668dbb34" />

<img width="736" height="336" alt="Scherm­afbeelding 2025-12-06 om 17 32 38" src="https://github.com/user-attachments/assets/7132aa94-e296-46cb-93f8-c87ba8d06f84" />

**RECAP**
* The first time you define a variable, you have to define it with let.
* The next time you use that variable, you should NOT use let anymore. Directly use the variable by its name.
* variable + 3 performs an operation that adds 3 to the variable. It does NOT modify the variable.
* Be careful of hardcoding. Do not replace variable + 3 with a number because we want our code to work for any value given to variable

# Addition & multiplication

<img width="709" height="114" alt="Scherm­afbeelding 2025-12-06 om 17 46 06" src="https://github.com/user-attachments/assets/b9c01a2a-dfb5-4aac-8602-461fdd8b23af" />

<img width="702" height="114" alt="Scherm­afbeelding 2025-12-06 om 17 46 16" src="https://github.com/user-attachments/assets/5f1c4dc8-8161-4322-ac2f-92343ff300c6" />

<img width="702" height="165" alt="Scherm­afbeelding 2025-12-06 om 17 50 36" src="https://github.com/user-attachments/assets/207d4243-ff9a-419e-afcf-fd6df3ba82f4" />


# CHAPTER RECAP
*     The first time you define a variable, you have to define it with let
*     The next time you use that variable, you should NOT use let any more. Just directly use the variable by its name.
*     variable + 3 performs an operation that adds 3 to the variable. It does NOT modify the variable.
*     Be careful of hardcoding. Do not replace variable + 3 with a number because we want our code to work for any value given to variable.
*     The + operator adds the 2 numbers on its left and right
*     The * operator multiplies the 2 numbers on its left and right

# Introduction to functions

These are also examples of functions.

A function is a reusable piece of code that performs some logic and gives you a result.

For example, a sum function is a function that sums 2 numbers and returns the result.
For example, assuming we have a function sum, then writing sum(3, 5) will give us the sum of 3 and 5 which is 8.

The function sum will then contain the needed logic to compute the sum of these 2 numbers.


<img width="772" height="386" alt="Scherm­afbeelding 2025-12-06 om 18 02 51" src="https://github.com/user-attachments/assets/8dfaed35-4f1e-49c6-8b97-fb76202cc917" />

<img width="751" height="488" alt="Scherm­afbeelding 2025-12-06 om 18 03 01" src="https://github.com/user-attachments/assets/247d78ce-a35b-4853-b06a-eb129f6d1e98" />

The function keyword

The function keyword is used to define a function. This allows you to group related code logic together to make a reusable task. More on that later on.
The return keyword

As you can see, the last line of that function is return.
This is an important keyword. return is used to give the result of the function.

Let's take an example in English:

    What is the result of doubling 4?
    The result is 8

By having return number * 2 you're saying that the result of the double function is: number * 2 which in this example would be 8.

We will dive deeper into how return works in the next few chapters, for now, remember that most functions will need to give the result of the computation by having a return at the end.

Note that the return keyword can only be used inside a function.

<img width="738" height="237" alt="Scherm­afbeelding 2025-12-06 om 18 09 09" src="https://github.com/user-attachments/assets/06b84b4c-a536-4c41-b678-2965e40f5fac" />


RECAP
* function is a reusable piece of code that performs some logic and gives you a result
* The return keyword allows the function to give the result of its computation.
* return keyword can only be used inside a function.


<img width="796" height="309" alt="Scherm­afbeelding 2025-12-06 om 18 40 00" src="https://github.com/user-attachments/assets/52467ca8-c868-4eff-83d4-296d1c2ce434" />

<img width="1691" height="241" alt="Scherm­afbeelding 2025-12-06 om 18 40 21" src="https://github.com/user-attachments/assets/c2796139-1ae6-49d0-810a-00c189429646" />

CHAPTER RECAP
* A function is a reusable piece of code that performs some logic and gives you a result
* The return keyword allows the function to give the result of its computation.
* return keyword can only be used inside a function.
* A parameter is a variable that a function receives.
* Most functions will use that variable they receive and will compute the result based on it.
* To call a function, you have to start with its name, then opening parentheses (, then the value you want to give to the parameter, and then a closing parenthesis )

# Multiple parameters

<img width="753" height="234" alt="Scherm­afbeelding 2025-12-06 om 18 54 21" src="https://github.com/user-attachments/assets/0cf16bbc-0a75-4f41-aa83-a4386cfb25f7" />

<img width="752" height="524" alt="Scherm­afbeelding 2025-12-06 om 18 54 32" src="https://github.com/user-attachments/assets/09318365-e772-45e3-82c5-3bdd9a5fc150" />

RECAP
* Functions can have multiple parameters, they should be separated by a comma (and a space for readability)
* The argument is a value passed to a function. The argument becomes the parameter for that specific function call.

# Variable scope
<img width="804" height="531" alt="Scherm­afbeelding 2025-12-06 om 19 19 56" src="https://github.com/user-attachments/assets/0b06b0ef-ce00-44b2-8a33-3be44c69cdf9" />


<img width="734" height="301" alt="Scherm­afbeelding 2025-12-06 om 19 25 02" src="https://github.com/user-attachments/assets/61cd5099-2cc6-4921-a4a1-711c424cd0bb" />


<img width="854" height="173" alt="Scherm­afbeelding 2025-12-06 om 19 31 58" src="https://github.com/user-attachments/assets/f1098f16-5bdd-4623-a45c-f86c6cb995c6" />

RECAP
* The parameters of a function are only accessible inside that function. (This concept is called variable scope)
* You can store/save the result of a function in a variable.

# Chapter recap

* Functions can have multiple parameters, they should be separated by a comma (and a space for readability)
* The argument is a value passed to a function. The argument becomes the parameter for that specific function call.
* The parameters of a function are only accessible inside that function. (This concept is called variable scope)
* You can store/save the result of a function in a variable.

# Intro to strings

In the first few chapters, you learned about numbers. In this one, you will learn about strings.

Programming languages have what we call data types, these are the different types that variables can hold. In real life, a number (for example 35) is different than a name (for example "Sam"). One of them is a number, the other one is a string.

<img width="770" height="447" alt="Scherm­afbeelding 2025-12-06 om 23 07 59" src="https://github.com/user-attachments/assets/5b859570-4a44-474a-b47f-45ed468883e3" />

<img width="812" height="370" alt="Scherm­afbeelding 2025-12-06 om 23 09 03" src="https://github.com/user-attachments/assets/678e0c64-e419-4e50-ad7f-afe685e5eee3" />

RECAP
* A string is a text, a set of characters that you may write to represent a name, city, country, description, product title, etc.
* Strings have to start with a double quote " and end with one.
* Forgetting the double quotes around strings is the most common mistake that beginners make.

# String length

<img width="746" height="555" alt="Scherm­afbeelding 2025-12-06 om 23 16 49" src="https://github.com/user-attachments/assets/156a198c-97e9-4782-aed1-ed640aae24d9" />

<img width="738" height="318" alt="Scherm­afbeelding 2025-12-06 om 23 17 36" src="https://github.com/user-attachments/assets/127ff19d-4cd7-43a3-8e30-f7ab53a932d8" />

<img width="736" height="425" alt="Scherm­afbeelding 2025-12-06 om 23 26 40" src="https://github.com/user-attachments/assets/5e35aac3-03dd-42b7-ab5f-6d16c0d00408" />

RECAP
* .length is a property of strings that returns the number of characters in a string.

<img width="1646" height="833" alt="Scherm­afbeelding 2025-12-06 om 23 28 50" src="https://github.com/user-attachments/assets/edd36bd3-c738-40ee-b688-62799d998924" />

RECAP
* A string is a text, a set of characters that you may write to represent a name, city, country, description, product title, etc.
* Strings have to start with a double quote " and end with one.
* Forgetting the double quotes around strings is the most common mistake that beginners make.
* .length is a property of strings that returns the number of characters in a string.

# Console.log

<img width="738" height="656" alt="Scherm­afbeelding 2025-12-06 om 23 34 30" src="https://github.com/user-attachments/assets/7889d1ac-2895-4802-b469-f6f65a31ebfc" />

Recap
* console.log() allows you to visualize your code in the console.
* The console is only visible to you (the developer), but not the end-user.
* console.log() helps you find bugs.

# Console.log & functions

<img width="724" height="660" alt="Scherm­afbeelding 2025-12-06 om 23 42 18" src="https://github.com/user-attachments/assets/f00d3e3d-6c45-4993-aa3d-044282c4af28" />

Recap
* console.log does NOT replace return
* console.log will never modify the result of a function; it will just show you a string or a number in the Console.

# Sample usage

<img width="1649" height="272" alt="Scherm­afbeelding 2025-12-06 om 23 52 06" src="https://github.com/user-attachments/assets/82653e36-32e7-474f-9825-65dd0bab4e1c" />

Chapter recap
* console.log() allows you to visualize your code in the console.
* The console is only visible to you (the developer), but not the end-user.
* console.log() helps you find bugs.
* console.log does NOT replace return
* console.log will never modify the result of a function; it will just show you a string or a number in the Console.
* Sample usage is meant to show you examples of how your functions will be called.
* We will often console.log the sample usage so that you can see its values in the console.
* Beware of hardcoding - the sample usage is only meant as an example.

**String methods**

In this chapter, we'll learn about 2 methods that you can call on strings.

These are not properties but are rather methods. The reason why there's a distinction is that methods will perform an operation on the string. Let's see what that means by checking out the first method:

METHODE 1 - .toUpperCase()

<img width="734" height="741" alt="Scherm­afbeelding 2025-12-06 om 23 56 53" src="https://github.com/user-attachments/assets/01082559-b4dd-45c6-b71e-ac9d33fcac0a" />

METHODE 1 - .toLowerCase()

<img width="742" height="742" alt="Scherm­afbeelding 2025-12-06 om 23 57 19" src="https://github.com/user-attachments/assets/f19f145a-d58d-4131-8640-759e7c86201e" />

<img width="737" height="361" alt="Scherm­afbeelding 2025-12-07 om 00 09 29" src="https://github.com/user-attachments/assets/4b64cf8e-9a38-4cd3-ade4-0d6ef1e9dd77" />
12-07 om 00.08.33.png…]()

RECAP
* The .toUpperCase() method makes a new copy of a string while converting every single character to uppercase.
* The .toLowerCase() method creates a copy of the string that is all in lower case.
* Pay attention to the way those methods are called: .toUpperCase() with a capital U and capital C. Same for .toLowerCase() with a capital L and capital C.
* he () at the end of the method are required.

<img width="579" height="496" alt="Scherm­afbeelding 2025-12-07 om 00 22 40" src="https://github.com/user-attachments/assets/62fc5e15-f8d4-4468-9d99-8175077a37dd" />

# Project recap

* Define variables
* Use operations (+, -, /, *)
* Complete existing functions
* Work with numbers
* Work with strings


# Booleans

<img width="763" height="714" alt="Scherm­afbeelding 2026-01-27 om 20 41 38" src="https://github.com/user-attachments/assets/aecd328a-4429-4729-9c4c-b5d605feab5e" />

# Comparison Operators

In this chapter, we'll learn how to ask our program some basic questions, such as:

*     Is the age of the user 18?
*     Is the age strictly greater than 18?
*     Is the age greater than or equal to 18?
*     Is the age less than 18?

**Strictly greater than**
<img width="741" height="746" alt="Scherm­afbeelding 2026-01-27 om 20 47 58" src="https://github.com/user-attachments/assets/9c9d9fc0-045f-4900-bfbb-90d017a06412" />

**Greater than or equal**
<img width="804" height="388" alt="Scherm­afbeelding 2026-01-27 om 20 49 01" src="https://github.com/user-attachments/assets/7e7a928c-98f6-46ad-8b50-90c0ecd374e7" />

**Strictly less than**
<img width="769" height="286" alt="Scherm­afbeelding 2026-01-27 om 20 49 31" src="https://github.com/user-attachments/assets/2524c551-276b-4ff8-83e3-66abcacb9750" />

**Less than or equal**
<img width="725" height="140" alt="Scherm­afbeelding 2026-01-27 om 20 50 05" src="https://github.com/user-attachments/assets/ef17035e-c6f5-4f85-a109-18e0f48d650d" />

# Chapter Recap
<img width="731" height="441" alt="Scherm­afbeelding 2026-01-27 om 20 51 54" src="https://github.com/user-attachments/assets/2464628f-6811-4339-8f4c-cd41bf28596b" />

Voorbeeld som:

<img width="494" height="628" alt="Scherm­afbeelding 2026-01-27 om 21 03 32" src="https://github.com/user-attachments/assets/1dd89675-d079-4d6e-bd2f-f43091935aeb" />

<img width="782" height="518" alt="Scherm­afbeelding 2026-01-27 om 21 09 57" src="https://github.com/user-attachments/assets/2793c14b-e39c-4f74-b404-7f854f1118cd" />

<img width="1088" height="781" alt="Scherm­afbeelding 2026-01-27 om 21 10 22" src="https://github.com/user-attachments/assets/35951c0d-5364-430a-ac6a-cc4de7c002d9" />


# Equality comparison

<img width="764" height="583" alt="Scherm­afbeelding 2026-01-27 om 21 16 54" src="https://github.com/user-attachments/assets/b07968c9-f640-4950-809c-6168415bda80" />

<img width="781" height="470" alt="Scherm­afbeelding 2026-01-27 om 21 17 41" src="https://github.com/user-attachments/assets/ecd59624-bd8e-422b-8bc2-ed92b977b9b9" />

# Chapter Recap

<img width="741" height="598" alt="Scherm­afbeelding 2026-01-28 om 20 50 26" src="https://github.com/user-attachments/assets/21df0bc1-0b4d-4975-952e-bee75472531a" />

# Intro 'If Conditions'
<img width="753" height="543" alt="Scherm­afbeelding 2026-01-28 om 20 51 38" src="https://github.com/user-attachments/assets/55f0f143-b7f1-4daf-a2b7-19fe58e99c61" />

<img width="748" height="709" alt="Scherm­afbeelding 2026-01-28 om 20 52 25" src="https://github.com/user-attachments/assets/0875b7e2-0b77-49bd-ae09-b9de60727625" />

<img width="744" height="320" alt="Scherm­afbeelding 2026-01-28 om 20 52 35" src="https://github.com/user-attachments/assets/141616cb-f8d4-468c-9290-d1d58c369855" />

Voorbeeld som:
<img width="858" height="545" alt="Scherm­afbeelding 2026-01-28 om 20 53 13" src="https://github.com/user-attachments/assets/8fce73cb-a776-4514-a547-7a483a2ee2bd" />


# Branching

https://learnprogramming.online/app.html?id=678




