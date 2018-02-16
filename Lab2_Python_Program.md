### **_Author_**

***

### Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 34

***

### _**Objective**_

The objective of this Lab 2 Assignment is to learn python basic and get familiar with it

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

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/1_Dictionary_fetch_range_output.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/2_Contact_list_output.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/3_Library_mgmt_service_output.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/4_Numpy_frequent_number_output.JPG)

### _**Explain the implementation including code snippet**_

_**Question 1**_

Get min and max range and loop through dictionary by value and print key

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/1_Dictionary_fetch_range_code.JPG)

_**Question 2**_

Print the 4 choice.

choice 1 ,Gets the name to display and loop through the input and print it.

choice 2 ,Gets the number to display and loop through the input and print it.

choice 3 ,To edit the contact, enter the name first , later we can edit either number or email by looping through and editing it

choice 4,exit the program by break


![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/2_Contact_list_code.JPG)

_**Question 3**_

This Library management service have 5 class namely Person(parent class) , student (child class of person class) and librarian (child class of person class) ,Book class and Lend_book(multiple inheritance of student and book)

Person class has a constructor which initialize two fields namely name and email. It also have display method to print name and email

Student class which is child class of person also has constructor which make super call to parent constructor and initialize studentid and increment student count whenever a new student object is created.It also have display method to print name and email by super call to parent class along with studentid.

Librarian class which is child class of person also has constructor which make super call to parent constructor and initialize employee id

Book class has a constructor which initialize two fields namely book_name, author and book_id.It also have display method to print book_name, author and book_id 

Lend_Book class multiple inheritance of student and book has a super call of constructor available in its parent class.

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/3_Library_mgmt_service_code1.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/3_Library_mgmt_service_code2.JPG)

_**Question 4**_

Generate 10 random integer and print the frequent by numpy method bincount with argmax

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab2_Python_Program/Documentation/4_Numpy_frequent_number_code.JPG)