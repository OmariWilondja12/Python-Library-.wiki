_**def my_function():**_
 _**print("Hello from a function")**_

_In the above code, I defined a function called my_function and inside that function I want it to print a string that says hello from a function. _

_**def my_function():**_
 _**print("Hello from a function")**_
_**my_function()**_

_In the above example, I am calling the function simply by typing the name of the function and adding parentheses at the end._ 


_**def Mkochi_famille(name):**_
   _**print(name + " Wilondja")**_
_**Mkochi_famille("Lavie")**_
_**Mkochi_famille("Omari")**_
_**Mkochi_famille("Shukuru")**_


_print(name + " wilondja") - This line prints the name parameter that was passed into the function, concatenated with the string " Wilondja"._

_Mkochi_famille("Lavie") - This line calls the my_function function and passes in the string "Lavie" as the name parameter. This causes the function to print "Omari Wilondja"._

_Mkochi_famille("Omari") - This line calls the my_function function again, passing in the string "Omari" as the name parameter. This causes the function to print "Omari Wilondja"._

_Mkochi_famille("Shukuru") - Finally, this line calls the my_function function once more, passing in the string "Shukuru" as the name parameter. This causes the function to print "Shukuru Wilondja"._


_Overall, this code demonstrates how to define and call a function in Python with one parameter. Each time the function is called with a different argument, it prints out the argument concatenated with the string "Wilondja"._


_**Parameters or Arguments?**_

_A parameter is a variable that is listed as part of a function definition. It serves as a placeholder for an argument that will be passed into the function when it is called._

_**Example: Mkochi_famille(name)**_

_In the above example, Mkochi_famille(name)is a parameter because it is defined in the function header_

__An argument is a value that is passed into a function when it is called. It corresponds to a parameter in the function definition and provides a concrete value for the parameter to work with.__

__**Example: Mkochi_famille("Lavie")**__

_In the above example, When the function is called with Mkochi_famille("Lavie"), "Lavie" is the argument that is passed in to the function and assigned to the name parameter._


**Number of Arguments: **
By default, a function must be called with the correct number of arguments. Meaning that if your function expects 2 arguments, you have to call the function with 2 arguments, not more, and not less.

def wilondja_family(first_name, last_name):
   print(first_name + " " + last_name)
wilondja_family("Shukuru", "Wilondja")
wilondja_family("Lavie", " Wilondja")
wilondja_family("Shukuru", "Wilondja")

def wilondja_family(first_name, last_name): - This line defines the wilondja_family function and specifies that it takes two parameters, first_name and last_name.

print(first_name + " " + last_name) - This line prints out the first_name and last_name parameters that were passed into the function, separated by a space.

wilondja_family("Shukuru", "Wilondja") - This line calls the wilondja_family function and passes in the string "Shukuru" as the first_name parameter and the string "Wilondja" as the last_name parameter. This causes the function to print "Shukuru Wilondja".

wilondja_family("Lavie", "Wilondja") - This line calls the wilondja_family function and passes in the string "Shukuru" as the first_name parameter and the string "Wilondja" as the last_name parameter. This causes the function to print "Lavie Wilondja".

wilondja_family("Omari", "Wilondja") - This line calls the wilondja_family function and passes in the string "Shukuru" as the first_name parameter and the string "Wilondja" as the last_name parameter. This causes the function to print "Omari Wilondja".













