You can also send arguments with the key = value syntax. This way the order of the arguments does not matter.

def wilondja_last_born(child1, child2, child3):
   print("Wilondja youngest son is " + child3)
wilondja_last_born(child1="Lavie",child2="Omari", child3="Shukuru")


The wilondja_last_born function you have defined takes in three arguments: child1, child2, and child3. In my example, Im calling the function with named arguments, which means that you are explicitly specifying the name of each argument and its value.

Specifically, you are calling the function with child1="Lavie", child2="Omari", and child3="Shukuru". When the function is executed, the values of these arguments will be passed in and stored in the corresponding variables child1, child2, and child3.

Inside the function, you are printing out a string that says "Wilondja youngest son is " followed by the value of the child3 variable. Since you passed in "Shukuru" as the value for child3, the output of the function will be: Wilondja youngest son is Shukuru


**Default Parameter Value**

The following example shows how to use a default parameter value. If we call the function without argument, it uses the default value:


def African_countries(country="BraCongo"):
   print("I am from " + country)
African_countries("Kenya")
African_countries("Burundi")
African_countries()
African_countries("DRC")


The African_countries function you have defined takes in one optional parameter country. If a value is passed for country, that value will be used when printing out the message "I am from " + country. If no value is passed for a country, the default value of "BraCongo" will be used.

African_countries("Kenya"): This will print "I am from Kenya", since you have passed in "Kenya" as the value for the country parameter.

African_countries("Burundi"): This will print "I am from Burundi", since you have passed in "Burundi" as the value for the country parameter.

African_countries(): This will print "I am from BraCongo", since no value is passed for the country parameter and the default value of "BraCongo" is used.

African_countries("DRC"): This will print "I am from DRC", since you have passed in "DRC" as the value for the country parameter.










