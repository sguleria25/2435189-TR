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

This repository serves as the daily diary for my Four Weeks Training conducted at Guru Nanak Dev Engineering College. The training focused on Data Exploration, Machine Learning, and Generative AI concepts through the development of an **AI-Powered Discussion Intelligence Platform**. The project involved working with real meeting transcripts from the AMI Meeting Corpus to analyze discussions, speaker participation, and speaking patterns. It covered data preprocessing, exploratory data analysis, feature engineering, machine learning model development, and model optimization. Each entry summarizes the concepts learned and practical activities performed throughout the training program.

---

## Daily Work Log

| Day | Date | Work Done |
|---|---|---|
| 1 | 30-06-2026 | Today, we were introduced to the fundamentals of Data Science, Data Exploration, Machine Learning, and Generative AI. We discussed how data-driven techniques can be used to analyze real-world information and extract meaningful insights. We were also introduced to the project, AI-Powered Discussion Intelligence Platform, which focuses on analyzing meeting discussions and speaker participation. The overall project workflow and the role of data preprocessing, analysis, and machine learning were discussed. |
| 2 | 01-07-2026 | Today, we explored the AMI Meeting Corpus, which contains real meeting recordings and their associated transcript annotations. We studied the structure of XML files and understood how word-level transcript information, speaker identifiers, and timestamps are stored. We explored the process of extracting useful information from XML annotations using Python's ElementTree and Pandas libraries. We also understood how individual words can be grouped into complete utterances using timestamp gaps. |
| 3 | 02-07-2026 | Today, we worked on Data Cleaning and Preprocessing of the extracted AMI meeting transcripts. We handled missing speaker information by assigning an appropriate default value and removed empty utterances from the dataset. We applied text cleaning to standardize transcript content and converted timestamp columns into suitable numerical formats. We also inspected missing values and identified unusual utterances using the Interquartile Range (IQR) method based on word count. The cleaned transcript dataset was exported into CSV format for further analysis. |
| 4 | 03-07-2026 | Today, we performed Exploratory Data Analysis (EDA) on the cleaned meeting transcript dataset using Pandas. We analyzed the number of utterances and total words spoken by each speaker role to understand participation patterns. We calculated speaking time for different speakers and examined meeting durations across the corpus. We also identified frequently occurring words and analyzed conversation flow by examining which speaker spoke after another within individual meetings. |
| 5 | 06-07-2026 | Today, we focused on Data Visualization using Matplotlib and Seaborn to represent the findings obtained from EDA. We created bar charts to compare utterances across speakers and pie charts to visualize their share of total spoken words. We also generated histograms to examine word-count and meeting-duration distributions, along with a word cloud to display frequently used words. Additionally, we created heatmaps to visualize conversation flow and correlations between speaker-related features. These visualizations helped in understanding discussion patterns and speaker participation. |
| 6 | 07-07-2026 | Today, we worked on Feature Engineering using the cleaned transcript dataset. We created new features such as word count, character count, average word length, and utterance duration from the existing transcript information. We also calculated speaking speed using words per second and created a binary feature named `is_long` to identify utterances containing more than 20 words. These engineered features provided additional information about the length, duration, and speaking characteristics of individual utterances. |
| 7 | 08-07-2026 | Today, we explored Principal Component Analysis (PCA), a dimensionality reduction technique used to represent multiple numerical features in fewer dimensions. We selected five numerical features from the engineered transcript dataset and standardized them using StandardScaler. We then applied PCA to reduce these five features into two principal components, PC1 and PC2. A scatter plot was generated to visualize the transformed data, and the explained variance ratio was examined to understand the information retained by the components. |
| 8 | 09-07-2026 | Today, we performed Speaker Pattern Detection to understand the speaking behavior of different participants in the meeting transcripts. Using Pandas groupby and aggregation operations, we grouped the dataset according to speaker IDs. We calculated the total number of utterances, total words spoken, average utterance duration, and average speaking speed for each speaker. The resulting speaker-wise statistical information was exported into a separate CSV file for further analysis. |
| 9 | 10-07-2026 | Today, we implemented Anomaly Detection using the Isolation Forest algorithm to identify unusual observations in the meeting transcripts. We selected word count, utterance duration, and speaking speed as input features for anomaly identification. The contamination parameter was set to 0.03 to specify the expected proportion of anomalies. We used the model predictions to distinguish normal observations from anomalous ones and visualized the results using a scatter plot of duration against word count. |
| 10 | 13-07-2026 | Today, we explored Automated Exploratory Data Analysis (Auto-EDA) using the YData Profiling library. We generated an automated profiling report for the feature-engineered transcript dataset. The report included statistical summaries, feature distributions, correlation information, and data quality insights. We exported the report in HTML format for convenient inspection and saved the final feature-engineered dataset as a CSV file. This completed the advanced data exploration stage of the project. |
| 11 | 14-07-2026 | Today, we were introduced to Supervised Machine Learning and its applications in analyzing structured datasets. We explored the difference between Classification and Regression and understood how labeled data is used to train predictive models. In our project, we defined a classification task to identify whether a transcript utterance is long or short based on its word count. We selected features such as character count, average word length, utterance duration, and speaking speed as inputs for the classification model. |
| 12 | 15-07-2026 | Today, we implemented a Random Forest Classifier using the Scikit-learn library to predict long and short utterances. We divided the feature-engineered dataset into training and testing sets using an 80:20 split and maintained class distribution using stratified sampling. We applied StandardScaler to standardize the numerical input features before training the model. The classifier was trained using 100 decision trees, and predictions were generated on the testing dataset. This practical session helped us understand the implementation of a supervised classification model. |
| 13 | 16-07-2026 | Today, we focused on evaluating the performance of the classification model developed for the project. We calculated accuracy and generated a classification report to examine precision, recall, and F1-score. We also created a confusion matrix to understand the correct and incorrect predictions made by the classifier. Additionally, we applied five-fold cross-validation to evaluate model performance across different data splits. We analyzed feature importance to identify which input features contributed more towards predicting long and short utterances. |
| 14 | 17-07-2026 | Today, we implemented Regression using the Random Forest Regressor to predict the speaking duration of transcript utterances. We selected word count, character count, average word length, and speaking speed as input features, while utterance duration was used as the target variable. The dataset was divided into training and testing sets, and StandardScaler was applied to standardize the numerical features. The regression model was trained using 100 decision trees and used to generate duration predictions on unseen testing data. |
| 15 | 20-07-2026 | Today, we evaluated the performance of the regression model using Mean Absolute Error (MAE), Mean Squared Error (MSE), and R² score. We generated an Actual vs Predicted Duration scatter plot to compare the model's predictions with the actual speaking durations. We also saved the regression predictions and model evaluation results in CSV format for further use. Both classification and regression models were saved using Joblib, along with their respective scalers. Finally, we organized the model results, predictions, and evaluation outputs for integration into the project dashboard. |
| 16 | 21-07-2026 | Today, we explored Feature Selection, which helps identify the most relevant input features for machine learning models. We implemented the SelectKBest technique using the ANOVA F-test (`f_classif`) to evaluate the relationship between input features and the classification target. We examined the scores obtained for features such as character count, average word length, duration, and speaking speed. We also visualized the feature selection scores using a bar chart and exported the results into a CSV file. |
| 17 | 22-07-2026 | Today, we worked on integrating preprocessing, feature selection, and model training using a Machine Learning Pipeline. We implemented a Scikit-learn Pipeline consisting of StandardScaler, SelectKBest, and RandomForestClassifier. This approach combined multiple machine learning steps into a single structured workflow. We also learned how pipelines help maintain consistency during model training and evaluation by applying the same sequence of operations to the input data. |
| 18 | 23-07-2026 | Today, we studied Hyperparameter Tuning to improve the performance of the classification model. We implemented GridSearchCV to search for suitable combinations of model settings using five-fold cross-validation. We experimented with parameters such as the number of selected features (`k`), number of estimators (`n_estimators`), and maximum tree depth (`max_depth`). The search process evaluated different parameter combinations and identified the best-performing model configuration based on accuracy. |
| 19 | 24-07-2026 | Today, we evaluated the optimized machine learning model obtained through GridSearchCV. We used the best estimator to generate predictions on the testing dataset and calculated the final test accuracy. We also generated a classification report and confusion matrix to examine the model's predictive performance. Additionally, we analyzed feature selection scores and visualized the results using a bar chart. The GridSearchCV results, model predictions, and evaluation metrics were exported into CSV files for further analysis. |
| 20 | 27-07-2026 | Today, we completed the final stage of the Machine Learning and EDA Integration workflow. We saved the optimized machine learning model using Joblib for future use in the project. We also organized the model evaluation metrics, feature scores, GridSearchCV results, confusion matrix, and prediction outputs into their respective directories. We reviewed the complete project workflow, starting from raw AMI transcript processing and data exploration to feature engineering, model development, optimization, and evaluation. This marked the completion of the four-week training project on the AI-Powered Discussion Intelligence Platform. |

---

## Technologies and Libraries Used

| Category | Tools / Libraries |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Processing | ElementTree, Custom XML Parser |
| Data Visualization | Matplotlib, Seaborn, WordCloud |
| Feature Engineering | Pandas, NumPy |
| Dimensionality Reduction | PCA |
| Anomaly Detection | Isolation Forest |
| Automated EDA | YData Profiling |
| Machine Learning | Scikit-learn |
| Classification | Random Forest Classifier |
| Regression | Random Forest Regressor |
| Feature Selection | SelectKBest, ANOVA F-test |
| Hyperparameter Tuning | GridSearchCV |
| ML Pipeline | Scikit-learn Pipeline |
| Model Saving | Joblib |
| Dataset | AMI Meeting Corpus |

---

## Project Outcome

Successfully developed an AI-Powered Discussion Intelligence Platform workflow using real AMI meeting transcripts. The training covered the complete data science and machine learning process, including XML-based data extraction, transcript cleaning, exploratory analysis, visualization, feature engineering, dimensionality reduction, speaker pattern analysis, and anomaly detection. Supervised learning models were implemented for utterance classification and speaking-duration prediction. Feature selection, machine learning pipelines, and hyperparameter tuning were also performed to improve and evaluate the classification workflow. The project provided practical experience in applying data exploration and machine learning techniques to real-world discussion data.
