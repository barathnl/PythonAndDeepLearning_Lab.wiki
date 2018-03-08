### **_Author_**

***

### Name : Barath Naravula Loganathan

### UMKC Student ID : 16628941

### Class Student ID : 34

***

### _**Objective**_

Objective is assignment focus on to make one familiar with python machine learning.

### _**Input/output (screenshots)**_

Task 1:

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/1_LDA_Output.JPG)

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

_**Question 1 Explanation**_

Loaded iris data for classification from sklearn feature. Split the iris data to 20% testing data, 80% training data. Applied LDA using lda.fit and plot the graph using matplolib

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/1_LDA_Code.JPG)

_**Question 2 - Explanation**_

Loaded wine data for classification from scikit feature. Split the wine data to 20% testing data, 80% training data. Applied SVC with Linear kernel and RBF kernel and report the accuracy of both model

Linear model accuracy = 0.77

RBF model accuracy = 0.75


_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/2_SVC_Code.JPG)




_**Question 3 - Explanation**_

Reading the text file and break into token of separate individual word where we can apply lemmization, bigram and others. Using Lemmatization from NLTK libray, we apply lemmatization on the each words by looping

Later we apply the bigram on the text content by function called ngram from NLTK with paramr=eter as two to bigram text. Calculated the word frequency from the bi-gram words and store it into new list variable

Then we choose top five bi-grams from above saved list variable by looping

Later we go through the original text that you extracted from file to find all the sentences that matches with most repeated bi-grams and display them


_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/3_NLP_Code_1.JPG)

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/3_NLP_Code_2.JPG)

_**Question 4 - Explanation**_

Using Banking details which contain AccountID,Gender,Age,Annual income and credit score.

Then we use data of annual income ($k) with credit score and find the cluster with size of k=5 (small) and k=20(larger)
from the output we can see that centroid from 5 cluster is much less accurate than centroid from 20 cluster visually. Also classification is better when K=20 than K=5 because classification is more related, more accurate and closely group when k is larger

_**Code snippet**_

![](https://github.com/barathnl/PythonAndDeepLearning_Lab/blob/master/Lab3_Python_Program/Documentaion/4_KNN_Code.JPG)

