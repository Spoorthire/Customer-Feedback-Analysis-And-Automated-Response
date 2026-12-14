# Customer-Feedback-Analysis-and-Automated-Response

## Project Overview

This project focuses on analyzing customer reviews from a Women's Clothing E-Commerce dataset to understand customer satisfaction, identify common complaints, and explore ways to improve customer support through automated response generation.

Python is used for data cleaning, exploratory data analysis, text processing, complaint identification, and visualization. A Generative AI API integration is also implemented to demonstrate personalized customer support response generation.

## Objectives

- Analyze customer ratings and recommendation patterns.
- Identify critical customer reviews based on low ratings.
- Discover frequently mentioned complaint keywords.
- Categorize customer complaints into meaningful groups.
- Explore automated customer support response generation using Generative AI.

## Dataset

**Dataset:** Women's Clothing E-Commerce Reviews

The dataset contains customer reviews, ratings, product information, and recommendation details.

## Tools & Technologies

**Python** | **Pandas** | **NumPy** | **Matplotlib** | **Regular Expressions (re)** | **Collections (Counter)** | **OpenAI API** | **Jupyter Notebook**

## Project Workflow

1. **Data Loading and Exploration:** Loaded the dataset and examined its structure, columns, data types, and statistical summary.
2. **Data Cleaning:** Handled missing review text and titles, removed unnecessary columns and duplicate records.
3. **Text Preprocessing:** Cleaned customer reviews by converting text to lowercase and removing URLs, special characters, and extra spaces.
4. **Exploratory Data Analysis:** Analyzed customer ratings, average ratings, and product recommendation patterns.
5. **Critical Review Identification:** Identified reviews with ratings of 1 and 2 using a rule-based approach.
6. **Complaint Analysis:** Used keyword frequency analysis to identify common complaints and grouped them into categories.
7. **Automated Response:** Implemented an OpenAI API integration to generate personalized customer support emails and prepared fallback response drafts.
8. **Data Visualization:** Created charts to understand rating distribution, critical reviews, complaint keywords, and complaint categories.

## Project Outcomes

- Analyzed customer ratings and recommendation patterns to understand overall customer satisfaction.
- Identified critical reviews and categorized common complaints related to product quality, size and fit, delivery, returns, and customer experience.
- Developed a customer feedback analysis workflow with a Generative AI integration for customer support response generation and fallback response drafts.

## Key Learnings

- Gained practical experience in data cleaning and exploratory data analysis using Pandas.
- Learned text preprocessing and rule-based keyword analysis.
- Improved understanding of customer feedback analysis and complaint categorization.
- Explored integrating Generative AI into a customer support workflow.

## Project Limitations

The OpenAI API integration was implemented, but the API request could not be completed because the account had exhausted its available credits. Three fallback response drafts were prepared to demonstrate the response workflow.

No machine learning model was used in this project.

## Conclusion

This project demonstrates how Python-based data analysis and text processing can help businesses understand customer feedback, identify dissatisfaction areas, and explore automated customer support solutions.

