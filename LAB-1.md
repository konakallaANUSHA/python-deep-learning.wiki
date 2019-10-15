# **PYTHON LAB-1**

## **TEAM MEMBERS:**

ANUSHA KONAKALLA-17

PRATHYUSHA NARRA-25

## **INTRODUCTION:**
This lab documentation is all about the Python basic concepts like the  dictionaries, sets , tuples, lists and also  OOPS concepts along with machine learning concepts such as Naïve Bayes, SVM ,KNN, Linear Regression and Multiple Regression ,K-Means Clustering.

## ### **OBJECTIVE:**
The main objective is to   create exposure of Python basic concepts like Lists, Tuples, Dictionary, String operations, Sets, Object Oriented Programming .
•	To find the longest string from the given input string without repeating characters.

•	To create a list of tuples using keys as names and values as tuples from the defined dictionary.

•	To create an airline management system or library management system using oops concepts like inheritance.

•	Compare the clustering algorithms in scikit learn using beautiful soup.

•	Performing data analysis on data set that is chosen and also applying the classification algorithms

•	Applying k-means algorithm on the dataset chosen and also visualizing the clusters using matplotlib or the sea born an also calculating the silhouette score.

•	Summarizing a text file by tokenizing and lemmatization on words and also finding top trigrams and also concatenating the sentences 

•	To create multi regression on the data set chosen and also evaluating the result using   RMSE and R2.

### **Task-1:** 

Finding the longest substring without repeated characters.

### **Approach:**

•	First take the input string from the user.

•	Then initialize two strings one to store the given string and the other one to store the longest string.

•	Then we will initialize a set to remove the repeated characters from the string.

•	Then we have the for loop where we go through every characters if it exits add to the set and also the current string, if exists empty the set and current string.

•	Then check the length of the current string with the longest string if the length of the current string is greater than the longest string update it.

•	Then we print the longest substring along with its length.

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-1.png)

### **Task-2:**

Create a dictionary for the list of tuples using keys as the names and values as subject . 

### **Approach:** 

•	First we will consider the given list of tuples as an input .

•	Then we will initialize an empty dictionary.

•	We will use for loop where we go through each item in the list.

•	Then we will check if the key value is already present in the dictionary if it exists then append it to the current value.

•	And if doesn’t exist then we will add new key value pair to the dictionary.

•	Then finally we will print the sorted dictionary. 

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-2.png)

### **Task-3:**

For the library  management system, we  created Five Classes “Book details”, “Person”, “Librarian”, “Allotment” and “Student”. 

We used “Multiple Inheritance” to Create “student” and “Allotment” Classes. 

Basically we have inherited the “Allotment” from  librarian, then student class is inherited from Person, book details and allotment classes.

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-3.png)

### **Task-4:** 

comparison of the clustering algorithms in scikit-learn using beautifulsoups.

### **Approach:**

•	Importing the Essential Libraries:

          Import the "requests" library to fetch the page content 

          bs4 (Beautiful Soup) for parsing the HTML page content.

•	Collecting and Parsing a Webpage:

          Next we will make a GET request to the url and will create a parse Tree object(soup) with the help of BeautifulSoup and Python built-in "lxml" parser.

•	By specifying the class attribute of the table we are retrieving the table data; and by looping through the collected table data we are pulling headers by using th tags

•	By looping through rows of table by using tr tags and zipping the data with their headers and appending the obtained data to the table_data[] and exporting the obtained data to csv file.

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-4.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-4-CSV.png)

### **Task-5:**

Apply classification algorithms like Naïve bayes and SVM and KNN on chosen dataset.

### **Approach:**

•	Firstly cleaning up the data and dealing with the null values and then by using the train¬¬_ test_ split ,  we are splitting the data into train data and test data.

•	Then we will be creating an object, based on the required classifier. (Naive Bayes, KNN, SVM)

•	Then we train the model and then predict the output data.

•	After that we will compare our predicted data using an accuracy score.

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-5-code.png)


![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-5-op.png)

### **Task-6:**

Applying k-means and visualizing the dataset and also calculating the silhouette score.

### **Approach:**

•	We have used dataset named “car.csv”.

•	By pre-processing the data and dealing with null values we are performing the k-means.

•	By the elbow plot we decided to consider k value as 3.

•	Evaluated the Silhouette score for the dataset.

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-6-code.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-6-ELBOW.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-6-CLUSTER.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-6-OP.png)

### **Task-7:**

Summarizing a text file by tokenizing and lemmatization on words and also finding top trigrams and also concatenating the sentences.

### **Approach:**

•	First we are importing the data using beautiful-soups and storing it into file and then applying tokenization, parts of speech, trigrams and lemmatization techniques using nltk librabry.

•	Then we are extracting the top  trigrams based on their count, and pulling out the sentences which have these top trigrams by comparing the extracted top trigrams with the lines in the file and concatenating those sentences and capitalizing the top-trigrams

•	Finally displaying the sentences with the trigrams capitalized.

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-7-CODE.png)

COLLECTED DATA WHICH IS SAVED TO FILE:

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-7-COLLECTED%20DATA.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-7-OP.png)

### **Task-8:**

Performing Multiple Regression on the “house.csv” dataset and evaluating the model using RMSE and R2.

### **Approach:**

Imported the dataset and dealing with the null values

performing correlation with label 'PRICE' and dropping off the low correlated labels

splitting the data for test and train purpose and fitting the model to train data

predicting to the test data and calculating the R^2, RMSE, MSE and MAE values and plotting the scatterplot for predicted values and actual values.

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-8-CODE.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T-8-CORR.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T8-REG%20PLOT.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/lab-1/SCREENSHOTS/T8-OP.png)

VIDEO LINKS:

[PART-1](https://youtu.be/wmfZqLuuKzc)

[PART-2](https://youtu.be/MRaZ51igv08)




