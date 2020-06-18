Welcome to the Python_ICP4 wiki!

**Question 1.find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?**

**Solution:** Using Pandas read the use case data and mapped the 'Sex' column categorical values to numerical values then found correlation of Survived column against Sex column using corr() function.
Below is the screenshot attached of working code and output.

**Code:**

![](https://github.com/HarikaGurram/Python_ICP4/blob/master/correlation_code.PNG)

**Output:**

Below is the screenshot for correlation value between ‘survived’ column and ‘sex’ column

![](https://github.com/HarikaGurram/Python_ICP4/blob/master/correlation_output.PNG)


**Question 2. Implement Naïve Bayes method using scikit-learn libraryUse dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kdUse train_test_splitto create training and testing partEvaluate the model on testing partusing score and classification_report(y_true, y_pred)**

**Code:**

![](https://github.com/HarikaGurram/Python_ICP4/blob/master/naivebayes_code.PNG)

**Output:**

![](https://github.com/HarikaGurram/Python_ICP4/blob/master/naivebayes_output.PNG)



**Question 3. Implement linear SVMmethodusing scikit libraryUse the samedataset aboveUse train_test_splitto create training and testing partEvaluate the model on testing partusing score and classification_report(y_true, y_pred)Which algorithm you got better accuracy? Can you justify why?**

**Answer**

**SVM perform better as they can handle non-linearities in the data. Naive Bayes performs best when the features are independent of each other which often does not happen in real.**

**Code:**

![](https://github.com/HarikaGurram/Python_ICP4/blob/master/svm_code.PNG)

**Output:**
 
![](https://github.com/HarikaGurram/Python_ICP4/blob/master/svm_output.PNG)