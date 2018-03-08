### **_Author_**

***

### Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 34

***

### _**Objective**_

Objective is assignment focus on to make one familiar with python machine learning.

### _**Input/output (screenshots)**_

Task 2:

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/2_SVC_Output.JPG)

Task 3:

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/3_NLP_1.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/3_NLP_2.JPG)

Task 4:

(K=5)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/4_KNN_Output1.JPG)

(k=20)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/4_KNN_Output2.JPG)

### _**Explain the implementation including code snippet**_

_**Question 1**_

_**Code snippet**_

_**Explanation**_


_**Question 2**_

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/2_SVC_Code.JPG)

_**Explanation**_

Loaded wine data for classification from scikit feature. Split the wine data to 20% testing data, 80% training data. Applied SVC with Linear kernel and RBF kernel

_**Question 3**_

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/3_NLP_Code_1.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/3_NLP_Code_2.JPG)

_**Explanation**_

Reading the text file and break into token of separate individual word where we can apply lemmization, bigram and others. Using Lemmatization from NLTK libray, we apply lemmatization on the each words by looping

Later we apply the bigram on the text content by function called ngram from NLTK with paramr=eter as two to bigram text. Calculated the word frequency from the bi-gram words and store it into new list variable

Then we choose top five bi-grams from above saved list variable by looping

Later we go through the original text that you extracted from file to find all the sentences that matches with most repeated bi-grams and display them

_**Question 4**_

Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.

For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/4_KNN_Code.JPG)

_**Explanation**_