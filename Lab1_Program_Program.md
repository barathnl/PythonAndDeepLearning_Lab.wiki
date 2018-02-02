### **_Author_**

***

### Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 34

***

### _**Objective**_

The objective of this Lab 1 Assignment is to learn python basic and get familiar with it

### _**Feature**_

The main feature of python

* Object-oriented
* GUI Programming
* Python is Interpreted at runtime
* Python is Interactive programming language

### _**Configuration**_

Install Python from https://www.python.org/ . 

Also install PyCharm from https://www.jetbrains.com/pycharm/ and configure your Python interpreter in PyCharm

### _**Input/output (screenshots)**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/1_password_validation_Output1.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/1_password_validation_Output2.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/2_Sentence_Manipulation_Output.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/3_Sum_to_Zero_Output.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/4_List_Comparsion_Output.JPG)

### _**Explain the implementation including code snippet**_

_**Question 1**_

For any web application login, the user password need to be validated against database rules. For My UMKC web application following are the criteria for valid password:

a) The password length should be in range 6-16 characters

b) Should have atleast one number

c) Should have atleast  one special character in [$@!*]

d) Should have atleast  one lowercase and atleast  one uppercase character

Use loops to write a python program for the above scenario.

_**Explaination**_

User enter the new password. Program checks whether the length of password is in range of 6 to 16. Later it uses regular expression the the password string to check whether it contain atleast one number, one special charater, one lower case letter and one upper case letter, then prints the corresponding password validation result

_**Code Snippet**_
![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/1_password_validation_code.JPG)

_**Question 2**_

Write a Pythonfunction that accepts a sentence of words from user and display the following:

a) Middle word

b) Longest word in the sentence

c) Reverse all the words in sentence 

_**Explaination**_

First user enter the sentence where is split in each and every word in sentence.Then program finds middle of the sentence in two ways, if there are even number of word in sentence then print middle two words or if there are even number of word in sentence then print middle one words. Longest word is printed based on the length of word. Reverse each word in sentence by reading each word from last index and printed in loop

_**Code Snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/2_Sentence_Manipulation_code.JPG)

_**Question 3**_

Given a list of n number, write a Python program to find triplets in the list which gives the sum of zero.

_**Explaination**_

Three for loop is us\sed to loop around user entered numbers to find three number such that its sum is zero

_**Code Snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/3_Sum_to_Zero_code.JPG)

_**Question 4**_

Consider the following scenario. You have a list of students who are attending class “Python” and another list of students who are attending class “Web Application”.

Find the list of students who are attending both the classes. Also find the list of students who are not common in both the classes. Print it.

_**Explaination**_

User enter two separate list containing student's name for python class and web development class. Two list are first sorted and then using for loop and if loop, common and uncommon student list is found

_**Code Snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab1_Python_Program/Documentation/4_List_Comparsion_code.JPG)

### _**Explain about the deployment**_

Right click the python program in PyCharm and select Run

### _**Reference**_

https://www.google.com/

https://www.stackoverflow.com/

https://www.tutorialpoint.com/

https://www.google.com/search?q=python+line+into+list&oq=python+line+into+&aqs=chrome.0.0j69i57j0l4.8395j0j7&sourceid=chrome&ie=UTF-8

http://appcrawler.com/wordpress/2010/10/22/quick-way-to-compare-two-python-lists/

