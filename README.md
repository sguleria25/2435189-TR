# 2435189-TR-102
# Four Weeks Training Daily Diary
## Guru Nanak Dev Engineering College

## Student Details

| Field | Details |
|---|---|
| Name | Sukhmani Guleria |
| URN | 2435189 |
| Branch | Computer Science and Engineering |
| Section | CSE-E2 |
| Training | Four Weeks Training |
| Organization | Guru Nanak Dev Engineering College |
| Duration | 30-06-2026 to 27-07-2026 |

---

## Introduction

This repository serves as the daily diary for my Four Weeks Training conducted at Guru Nanak Dev Engineering College. The training focused on Data Exploration, Machine Learning, and Generative AI concepts through the development of an **AI-Powered Discussion Intelligence Platform**. The project involved working with real meeting transcripts from the AMI Meeting Corpus to analyze discussions, speaker participation, and speaking patterns. It covered Python programming, data preprocessing, exploratory data analysis, feature engineering, machine learning model development, and model optimization. Each entry summarizes the concepts learned and practical activities performed throughout the training program.

---

## Daily Work Log

| Day | Date | Work Done |
|---|---|---|
| 1 | 30-06-2026 | Today, we were introduced to the fundamentals of Data Science and Data Exploration. We studied the difference between data and information, different types of data, and various sources and modalities of data. We also discussed the basics of Machine Learning and Generative AI and their applications in analyzing real-world information. The training project, AI-Powered Discussion Intelligence Platform, was introduced along with its objectives and overall workflow. |
| 2 | 01-07-2026 | Today, we explored Python programming fundamentals and commonly used data structures, including strings, lists, tuples, dictionaries, and sets. We understood how these structures help in storing, accessing, and manipulating data. We were introduced to the Pandas library and its DataFrame and Series structures for handling tabular datasets. We also explored the AMI Meeting Corpus, studied the structure of its XML transcript annotations, and understood how Python's ElementTree and Pandas can be used to extract speaker information, timestamps, and utterance text. |
| 3 | 02-07-2026 | Today, we worked on Data Cleaning and Preprocessing of the extracted AMI meeting transcripts. We inspected missing values, handled unavailable speaker information, removed empty utterances, and checked the dataset for duplicate records. We applied text cleaning to standardize transcript content and converted timestamp columns into suitable numerical formats. We also identified unusual observations using the Interquartile Range (IQR) method based on word count. The cleaned transcript dataset was exported into CSV format for further analysis. |
| 4 | 03-07-2026 | Today, we performed Exploratory Data Analysis (EDA) on the cleaned meeting transcript dataset using Pandas. We studied univariate analysis to examine individual features, bivariate analysis to compare related variables, and multivariate analysis to understand relationships among multiple features. We analyzed utterance counts, total words spoken, speaking time, and meeting durations across different speakers. We also examined frequently occurring words, speaker transitions, and correlations between numerical features to understand discussion patterns and participation. |
| 5 | 06-07-2026 | Today, we focused on Data Visualization using Matplotlib and Seaborn to represent the findings obtained from EDA. We created bar charts to compare utterances across speakers and pie charts to visualize their share of total spoken words. We also generated histograms to examine word-count and meeting-duration distributions, along with a word cloud to display frequently used words. Additionally, we created heatmaps to visualize conversation flow and correlations between speaker-related features. These visualizations helped in understanding discussion patterns and speaker participation. |
| 6 | 07-07-2026 | Today, we worked on Feature Engineering using the cleaned transcript dataset. We created new features such as word count, character count, average word length, and utterance duration from the existing transcript information. We also calculated speaking speed using words per second and created a binary feature named `is_long` to identify utterances containing more than 20 words. We understood how feature creation and transformation help convert raw data into meaningful inputs for machine learning models. These engineered features provided additional information about the length, duration, and speaking characteristics of individual utterances. |
| 7 | 08-07-2026 | Today, we continued working with engineered features and explored feature scaling and dimensionality reduction. We studied how StandardScaler standardizes numerical features so that variables with different ranges can be compared on a common scale. We then implemented Principal Component Analysis (PCA), selecting five numerical features from the transcript dataset and reducing them into two principal components, PC1 and PC2. We examined the explained variance ratio to understand the information retained after dimensionality reduction. A scatter plot was also generated to visualize the transformed data and identify patterns among observations. |
| 8 | 09-07-2026 | Today, we performed Speaker Pattern Detection to understand the speaking behavior of different participants in the meeting transcripts. Using Pandas groupby and aggregation operations, we grouped the dataset according to speaker IDs. We calculated the total number of utterances, total words spoken, average utterance duration, and average speaking speed for each speaker. We also explored how statistical summaries can help compare participation patterns across different speakers. The resulting speaker-wise statistical information was exported into a separate CSV file for further analysis. |
| 9 | 10-07-2026 | Today, we explored Pattern and Anomaly Detection techniques for identifying unusual observations in the meeting transcripts. We discussed statistical approaches such as the Z-score and Interquartile Range (IQR) for understanding outliers in numerical data. We implemented Anomaly Detection using the Isolation Forest algorithm, selecting word count, utterance duration, and speaking speed as input features. The contamination parameter was set to 0.03 to specify the expected proportion of anomalies. We used model predictions to distinguish normal observations from anomalous ones and visualized the results using a scatter plot of duration against word count. |
| 10 | 13-07-2026 | Today, we explored Automated Exploratory Data Analysis (Auto-EDA) using the YData Profiling library. We generated an automated profiling report for the feature-engineered transcript dataset. The report included statistical summaries, feature distributions, correlation information, missing-value analysis, and data quality insights. We examined how automated data profiling helps summarize a dataset and identify potential preprocessing requirements. We exported the report in HTML format for convenient inspection and saved the final feature-engineered dataset as a CSV file. |
| 11 | 14-07-2026 | Today, we were introduced to Supervised Machine Learning and its applications in analyzing structured datasets. We explored the difference between Classification and Regression and understood how labeled data is used to train predictive models. In our project, we defined a classification task to identify whether a transcript utterance is long or short based on its word count. We selected features such as character count, average word length, utterance duration, and speaking speed as inputs for the classification model. We also discussed the importance of training and testing datasets in evaluating supervised learning models. |
| 12 | 15-07-2026 | Today, we implemented a Random Forest Classifier using the Scikit-learn library to predict long and short utterances. We studied the working of Decision Trees and how Random Forest combines multiple decision trees to improve prediction performance. We divided the feature-engineered dataset into training and testing sets using an 80:20 split and maintained class distribution using stratified sampling. We applied StandardScaler to standardize the numerical input features before training the model. The classifier was trained using 100 decision trees, and predictions were generated on the testing dataset. |
| 13 | 16-07-2026 | Today, we focused on evaluating the performance of the classification model developed for the project. We calculated accuracy and generated a classification report to examine precision, recall, and F1-score. We also created a confusion matrix to understand the correct and incorrect predictions made by the classifier. Additionally, we applied five-fold cross-validation to evaluate model performance across different data splits. We analyzed feature importance to identify which input features contributed more towards predicting long and short utterances and reviewed the overall progress of the project. |
| 14 | 17-07-2026 | Today, we continued exploring tree-based machine learning algorithms, particularly Decision Trees and Random Forest classifiers. We studied how Decision Trees make predictions using feature-based splitting and how Random Forest combines predictions from multiple trees. We further examined the implementation of the Random Forest Classifier used in our project for identifying long and short transcript utterances. We reviewed its input features, training process, and prediction results. This session helped strengthen our understanding of ensemble learning and its application to transcript analysis. |
| 15 | 20-07-2026 | Today, we focused on Regression techniques for predicting numerical values using supervised learning. We studied the basic concepts of Linear Regression and regularization approaches such as Ridge and Lasso Regression. For our project, we implemented a Random Forest Regressor to predict the speaking duration of transcript utterances. We selected word count, character count, average word length, and speaking speed as input features, while utterance duration was used as the target variable. The model was trained using 100 decision trees to generate duration predictions on unseen testing data. |
| 16 | 21-07-2026 | Today, we explored Feature Selection, which helps identify the most relevant input features for machine learning models. We studied filter-based feature selection methods and the concept of Variance Threshold for identifying features with very low variance. We implemented the SelectKBest technique using the ANOVA F-test (`f_classif`) to evaluate the relationship between input features and the classification target. We examined the scores obtained for features such as character count, average word length, duration, and speaking speed. We also visualized the feature selection scores using a bar chart and exported the results into a CSV file. |
| 17 | 22-07-2026 | Today, we worked on integrating preprocessing, feature selection, and model training using a Machine Learning Pipeline. We implemented a Scikit-learn Pipeline consisting of StandardScaler, SelectKBest, and RandomForestClassifier. We also studied the purpose of wrapper-based feature selection methods, including forward selection, backward elimination, RFE, and RFECV. We understood how feature selection helps reduce unnecessary input variables and how pipelines combine multiple machine learning operations into a single structured workflow. This approach helps maintain consistency during model training and evaluation. |
| 18 | 23-07-2026 | Today, we studied Hyperparameter Tuning to improve the performance of the classification model. We implemented GridSearchCV to search for suitable combinations of model settings using five-fold cross-validation. We experimented with parameters such as the number of selected features (`k`), number of estimators (`n_estimators`), and maximum tree depth (`max_depth`). We understood how hyperparameter tuning evaluates different model configurations to identify the best-performing combination. The search process selected the best model configuration based on accuracy. |
| 19 | 24-07-2026 | Today, we focused on the overall Machine Learning Pipeline and integration of the developed project components. We reviewed the complete workflow, including data collection, preprocessing, EDA, feature engineering, feature selection, model training, hyperparameter tuning, and evaluation. We used the optimized model obtained through GridSearchCV to generate predictions on the testing dataset and calculated its final accuracy. We also generated a classification report, confusion matrix, and feature selection visualizations. The model predictions, evaluation metrics, and GridSearchCV results were exported into CSV files, and the trained model was saved using Joblib for future use. |
| 20 | 27-07-2026 | Today, we completed the final stage of the training project by reviewing the developed machine learning models and their results. We studied model interpretation through feature importance to understand the contribution of individual input features towards model predictions. We reviewed the classification and regression evaluation results and organized the generated reports, feature scores, predictions, and model outputs into their respective directories. We also saved the trained models and their respective scalers using Joblib for future use. Finally, we reviewed the complete project workflow, from raw AMI transcript processing and data exploration to feature engineering, anomaly detection, model development, optimization, and evaluation. This marked the completion of the four-week training project on the AI-Powered Discussion Intelligence Platform. |

---

## Technologies and Libraries Used

| Category | Tools / Libraries |
|---|---|
| Programming Language | Python |
| Data Structures | Strings, Lists, Tuples, Dictionaries, Sets |
| Data Manipulation | Pandas, NumPy |
| Data Processing | ElementTree, Custom XML Parser |
| Data Visualization | Matplotlib, Seaborn, WordCloud |
| Feature Engineering | Pandas, NumPy |
| Feature Scaling | StandardScaler |
| Dimensionality Reduction | PCA |
| Anomaly Detection | Isolation Forest, IQR |
| Automated EDA | YData Profiling |
| Machine Learning | Scikit-learn |
| Classification | Random Forest Classifier |
| Regression | Random Forest Regressor |
| Model Evaluation | Accuracy, Precision, Recall, F1-score, MAE, MSE, R² |
| Feature Selection | SelectKBest, ANOVA F-test |
| Hyperparameter Tuning | GridSearchCV |
| ML Pipeline | Scikit-learn Pipeline |
| Model Saving | Joblib |
| Dataset | AMI Meeting Corpus |

---

## Project Outcome

Successfully developed an AI-Powered Discussion Intelligence Platform workflow using real AMI meeting transcripts. The training covered the complete data science and machine learning process, including Python programming, XML-based data extraction, transcript cleaning, exploratory data analysis, visualization, feature engineering, dimensionality reduction, speaker pattern analysis, and anomaly detection. Supervised learning models were implemented for utterance classification and speaking-duration prediction. Feature selection, machine learning pipelines, hyperparameter tuning, and model evaluation were also performed to improve and assess the classification workflow. The project provided practical experience in applying data exploration and machine learning techniques to real-world discussion data.
