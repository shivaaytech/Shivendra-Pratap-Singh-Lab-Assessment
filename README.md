# Shivendra-Pratap-Singh-Lab-Assessment
Name:Shivendra Pratap Singh
Employee code:8000
Email-id:shivendra.singh91@nic.in

GOT-A training in Artificial Intelligence under FSK Prime Project

Lab Assignment 1

 Create a visualization for Khubh Mela data. 
1. Plot the number of visitors over different days (Line Plot). 
2. Show the distribution of participants by city (Bar Chart). 
3. Use legends, gridlines, and save the plot.
   
Lab Assignment 2
Supervised Learning - Predicting SLA Breaches

An organization wants to use AI to automate office workflows first by predicting which files/tickets will miss their deadline and second by grouping incoming files into .

1. Load & Inspect the Local CSV -  eoffice_logs.csv

2. Run df.describe().round(1) to inspect the average days_pending and inter_dept_hops.

3.  Identify which columns represent inputs (features- X) and which column is the historical outcome (label - y).

4.   Train a Decision Tree and Logistic Regression model to flag incoming files at risk of breaching SLA deadlines.

5.   Read the top box of the plotted Decision Tree: Which single operational factor is the strongest predictor of an SLA breach?

6. Look at the Classification Report for class 1 (Breached) and Compare Precision (when the AI flags a file as risky, how
often is it right?) vs. Recall (out of all actual delayed files, what percentage did the AI catch?).


Lab Assignment 3
UnSupervised Learning 

Objective: Your IT security gateway receives thousands of emails daily. Instead of manually reading them or relying on pre-labeled training data, can K-Means Clustering automatically separate Promotional/Spam Blasts, Urgent/Aggressive Emails and Normal Office Communication?

1.   Load the dataset - spambase.csv
2.   Select 6 easy-to-understand email features
Hint: features = [ 
'word_freq_free',             # % of words that are "free"
 
'word_freq_money',            # % of words that are "money"
   
'word_freq_meeting',          # % f words that are "meeting"
 
'word_freq_business',         # % of words that are "business"
  
'char_freq_%21',              # % of characters that are "!"
  
'capital_run_length_average'  # Average length of ALL-CAPS words

]
Hide the class (Spam/Not Spam) column so the algorithm learns purely from patterns.
Run X.describe().round(2) to see the average values. 
Notice how capital_run_length_average has much larger numbers than word percentages this is why we must scale the data next.
Group Emails with K-Means Clustering with 3 clusters
Visualize the Email Clusters
Look at the cluster sizes: Are the emails split evenly or is one cluster a large normal group while the others are smaller specialized groups?
Change n_clusters=3 to n_clusters=2 and re-run. Does the Silhouette Score go up or down?
In unsupervised learning, the model outputs numbers (0, 1) not names. Inspect the average behavior of each cluster to name them.
Look at Average Feature Values per Cluster:
Which cluster has the highest "meeting" frequency?
Which cluster shouts with "!" and ALL-CAPS?
Look at Actual Spam Percentage: Even though the AI was never told which emails were spam, did it successfully isolate high-spam clusters from low-spam clusters?
Submit the Python code/notebook along with the generated output and a brief description of your findings in markdown cell.


Lab Assignment 4
District-Level News Analysis and Word Cloud Generation

Objective- To apply the text preprocessing, web scraping, and word frequency analysis techniques demonstrated during today's hands-on session.
Identify and explore five news websites covering news and events related to your respective district.
Extract relevant textual content from these live websites using web scraping techniques. 
Preprocess the extracted text using the NLTK library, applying the techniques demonstrated during the training session.
Perform word and trigrams frequency analysis on the cleaned text.
Generate a wordcloud based on the frequency of words, highlighting the most frequently occurring terms in the news articles. 
Submit the Python code/notebook along with the generated word cloud image and a brief description of your findings in markdown cell.
