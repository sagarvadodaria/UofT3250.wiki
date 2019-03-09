Welcome to the UofT3250 wiki!

## Project Description

Your team consists of 4 to 5 students. Each team will submit a project report in the format of Jupyter Notebook and its PDF version and will give a 10 minutes powerpoint presentation. In your project, you will perform the following steps on the selected dataset:

1. Data Preparation and Pre-prediction Analysis
 * Explore Data
 * Find statistics
 * Apply cluster analysis/Time series analysis and other methods you learned on data
2. Predictive Modeling (Classification) 
 * Classification using Decision Tree 
 * Classification using Naive Bayes
 * Choose one another classification algorithm of your choice, apply and describe it
 * Compare the results of the 3 techniques
3. Conclusions and Recommendations
	1. Data Preparation and Pre-prediction Analysis

The first and foremost step of data mining process is to understand the data and identify the research question(s). Here are some suggestions to explore and understand datasets:

●	Look at the attribute type; e.g., categorical, ordinal or quantitative.
●	Find max, min, mean and standard deviation of attributes.
●	Determine any outlier values (records) for each of the attributes or attributes under
●	consideration (min, max, std. dev, scatter plots, box plots or others can be used).
●	Analyze the distribution of numeric attributes (normal or other). 
●	Plot histograms for attributes of concern and analyze whether they have any influence on the class
●	Try to answer these questions by different visualization techniques:
○	Which attributes seem to be most linked to the class attribute?
○	Which attributes seem to be most linked to the class attribute?
○	Which attributes do you think can be eliminated or included in the analysis?
○	Determine whether the dataset has an imbalanced class distribution (same
○	proportion of records of different types or not).
	 2. Predictive Modeling (Classification)
After an overall understanding about the dataset, you can use classification algorithms, Decision Tree and Naïve Bayes. Also, choose a classification algorithm of your own choice, explain it a at a high level and compare your results
●	You will predict the class attribute by using each classification algorithm.
●	Determine the right strategy for dataset split: simple training or testing, 10-fold cross validation, 3-fold cross validation, etc.
●	Repeat the same process for Decision Trees, Naïve Bayes and the third classification algorithm of your choice.
●	Determine your performance measures (accuracy, recall, etc.).
●	Identify which algorithm performs well and in which settings.
	

	 3. Conclusions and Recommendations
State your major findings from different sections. State your recommendation to the company that they can put into place to solve their problem.

Datasets
Select only one of the following datasets for your group and solve the problem for this
company described for a particular dataset below. The class attribute of each dataset is highlighted.

NOTE: You can also select your own dataset by sharing the details with me. The procedure should be same, and you need to solve a classification problem.


### Bank Marketing Dataset

This dataset refers to the problem of telemarketing for a bank. The dataset is collected from
a Portuguese bank and the bank wants to have an effective telemarketing strategy to sell
long-term deposit accounts (e.g., bonds, saving accounts, etc.). These marketing
campaigns were based on phone calls and multiple contacts were often needed to
determine whether a customer would subscribe to a long-term deposit account. Your team of
data scientists will help this bank in determining such customers and devising an effective
telemarketing strategy by applying data analytics method on the given dataset.

1 – Age: Age of the customer (numeric).
2 - Job: Type of job (qualitative).
3 - Marital: Marital status (qualitative).
4 – Education: Education of the customer (qualitative).
5 - Default: Shows whether the customer has credit in default or not (qualitative).
6 - Balance: Average yearly balance in Euros (numeric).
7 - Housing: Shows whether the customer has housing loan or not (qualitative).
8 - Loan: Shows whether the customer has personal loan or not (qualitative/categorical).
9 - Contact: Shows how the last contact for marketing campaign has been made
(qualitative)
10 - Day: Shows on which day of the month last time customer was contacted (numeric).
11 - Month: Shows on which month of the year last time customer was contacted
(qualitative).
12 - Duration: Shows the last contact duration in seconds (numeric).
13 - Campaign: Number of contacts performed during the marketing campaign and for this
customer (numeric).
14 - Pdays: Number of days that passed by after the client was last contacted from a
previous campaign (numeric, -1 means client was not previously contacted).
15 - Previous: Number of contacts performed before this campaign and for this client
(numeric).
16 – Poutcome: Outcome of the previous marketing campaign (qualitative).
17 - Y – Class attribute showing whether the client has subscribed a term deposit or not (binary: "yes","no")

