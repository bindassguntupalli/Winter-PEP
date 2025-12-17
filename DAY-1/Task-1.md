\*\*Q1) What is a model learning rate? we should choose a high learning rate for getting quick results on training data. comment on the statement.

A)\*\* The learning rate decides how big the steps are when a model learns from data.
when a model learns it changes its weights to reduce the errors
low learning rate - safe and small changes

If we choose a very high learning rate, training may be faster but the model can make mistakes and not learn properly. So, using a high learning rate is not always good.



---



Q2)Explain One-hot encoding. Does the dimensionality of the dataset increase, decrease or remains constant after applying this technique?

A)One-hot encoding is a technique used to convert categorical data into numbers by creating new columns for each category

and marking the presence with 1 and absence with 0.

After applying one-hot encoding, the dimensionality of the dataset increases because more columns are added.



---

Q3)A Financial institution has just hired you to build a system which will decide what car insurance package to offer to different client. the information recorded about the client are gender age group (20, 20-35, 35-55, over 55) credit rating , occupation, number of accidents in the last year , car make, model year and the city where the person lives



the financial institution has a database roughly 20000 current clients. Explain each step by step how u would use a logistic regression approach to build the system



the answer should contain
-type of pbrlm u are dealing with
-how would u cater the categorical data using them as features in ur logistic regression model
-other relevant details

Type of problem:

This is a classification problem,  Logistic regression is suitable because it predicts probabilities for different classes.



Handling categorical data:

Categorical features such as gender, occupation, car make, city, and age group would be converted into numerical form using one-hot encoding, so they can be used as input features for logistic regression.

Model building and usage:

I would split the 20,000 client records into training and testing data, train a logistic regression model on the training set, and evaluate its performance. The trained model can then predict the probability of each insurance package for a new client and help decide the best offer.

---

\*\*Q4)Write the steps in designing an unsupervised ml model. How do we change the penalty parameter in case we have a condition of underfitting using regularization technique?
A)steps in designing an unsupervised ml model
1-understanding the problem and data
2-Data preprocessing
3-Feature extraction

4-choose an unsupervised algorithm

5-Train the model

6-Evaluate

Penalty parameter in case of underfitting

underfitting occurs when the model is too simple

and we should decrease the penalty parameter ,so that the model becomes less constrained and can learn more complex patterns




-------------------\*\*

**Q5)
Create an end-to-end ML models using logistic regression**

**Create an end-to-end ML models using KNN-classifier**

**Create an end-to-end ML models using Decision trees
Compare the accuracy score obtained from all three of them and analyze which works best
which algorithm out of the three has the highest value of FP and FN**

