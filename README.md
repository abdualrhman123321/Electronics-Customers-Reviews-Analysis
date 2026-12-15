Electronics Customer Reviews Analysis

Project Overview

This project focuses on analyzing customer reviews of electronics products to understand customer satisfaction, identify common positive and negative feedback, evaluate product performance, and explore review trends over time.

Using Python and Power BI, the project transforms raw customer review data into meaningful insights through data inspection, cleaning, exploratory data analysis (EDA), sentiment analysis, and interactive dashboard development.

The analysis is based on 175,395 customer reviews and provides insights into customer opinions, product experiences, and review patterns.

Project Objectives

The main objectives of this project are to:

- Evaluate overall customer satisfaction using star ratings.
- Analyze positive, negative, and neutral customer sentiment.
- Examine the relationship between star ratings and review sentiment.
- Identify common positive feedback and recurring customer complaints.
- Compare product performance based on review activity and negative feedback.
- Explore changes in review volume, ratings, and negative sentiment over time.
- Understand the relationship between helpful votes, sentiment, and review length.

Dataset Overview

Dataset Source: Hugging Face
Dataset Name: "stephaniestv/Electronics_Product_Review_With_Sentiment"

The dataset contains customer reviews of electronics products, including:

- Star ratings
- Review titles
- Review text
- Product identifiers
- Customer identifiers
- Review timestamps
- Helpful votes
- Verified purchase status
- Review sentiment labels

Dataset Summary

Description| Value
Original records| 175,907
Records after cleaning| 175,395
Original columns| 11
Final columns| 12
Duplicate records identified| 512
Missing title values identified| 8

An additional column named "clean_text" was created to support text-based analysis.

Tools & Technologies

Tool| Purpose
Python| Data analysis and processing
Pandas| Data manipulation and cleaning
NumPy| Numerical operations
Matplotlib| Data visualization
Jupyter Notebook| Analysis environment
Power BI| Interactive dashboard development

Project Workflow

1. Data Inspection

The dataset was examined to understand its structure, dimensions, data types, missing values, duplicate records, unique values, and statistical characteristics.

2. Data Cleaning and Preparation

The data preparation stage included addressing duplicate records, examining missing values, and preparing review text for further analysis.

A new column, "clean_text", was added to support text-based analysis.

The final dataset contained 175,395 records and 12 columns.

3. Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand the distribution of customer ratings, sentiment categories, and other relevant variables.

4. Customer Review Analysis

The analysis focused on customer satisfaction, review sentiment, positive feedback, negative complaints, product performance, and temporal patterns.

5. Power BI Dashboard Development

An interactive Power BI dashboard was developed to present the analytical findings through KPI cards, charts, tables, and interactive filters.

Key Analytical Questions

The project addresses the following analytical areas:

Customer Satisfaction

- What is the overall customer satisfaction level?
- How are customer star ratings distributed?
- What is the distribution of positive, negative, and neutral reviews?

Customer Feedback & Sentiment

- How consistent are star ratings with review sentiment?
- What aspects do customers praise most?
- What are the most common complaints in negative reviews?

Product Performance

- Which products receive the highest number of reviews?
- Which products receive the highest number of negative reviews?
- How does review volume vary across products?

Trends & Insights

- How does review volume change over time?
- How does the average product rating change over time?
- How does the percentage of negative reviews change over time?
- Do helpful votes differ across sentiment categories?
- What is the relationship between review length and customer ratings?

Key Findings

Customer Satisfaction

- Average star rating: 3.59 / 5
- Positive ratings (4–5 stars): 64.11%
- Negative ratings (1–2 stars): 28.08%

Sentiment Distribution

Sentiment| Reviews| Percentage
Positive| 105,999| 60.43%
Negative| 51,667| 29.46%
Neutral| 17,729| 10.11%

Customer Complaints

The most frequently identified complaint categories included:

Complaint Category| Count
Operational Failures| 4,659
Quality & Manufacturing Issues| 4,587
Compatibility & Connectivity| 741
Charging & Power Issues| 536
Installation & Usability| 292
Overheating| 271
Battery Issues| 90

Product Performance

The product with the highest review count was "B010BWYDYA", with 317 reviews in the displayed Top 10 product analysis.

The product with the highest number of negative reviews was "B075X8471B", with 73 negative reviews in the displayed Top 10 analysis.

Power BI Dashboard

The interactive dashboard consists of five pages:

1. Home

Project cover and dashboard introduction.

2. Customer Satisfaction

Presents customer satisfaction KPIs, rating distribution, sentiment distribution, and the relationship between star ratings and sentiment.

3. Customer Feedback & Sentiment

Highlights customer sentiment, positive feedback, and recurring negative complaints.

4. Product Performance

Explores product review volume, negative review counts, and product-level sentiment distribution.

5. Trends & Insights

Examines review volume, average ratings, and negative sentiment trends over time, alongside additional customer review insights.

Project Limitations

- The analysis depends on the available dataset and its existing fields.
- Product identifiers are available, but detailed product names and specifications are limited.
- Sentiment labels may not perfectly represent the actual meaning or context of every review.
- Keyword-based feedback classification may produce overlapping categories or imperfect matches.
- Some time-based analyses may be affected by differences in the number of reviews available for each year.

Future Improvements

Potential improvements include:

- Enhancing sentiment classification accuracy.
- Improving the identification of customer feedback topics.
- Expanding product-level performance analysis.
- Developing more detailed time-based comparisons.
- Adding further interactive features to the dashboard.

Repository Contents

The repository includes the project analysis notebook, dataset-related files, Power BI dashboard, and project documentation.

Conclusion

This project demonstrates how customer review data can be transformed into useful business insights through data analysis and visualization.

By combining Python-based analysis with Power BI dashboards, the project provides a structured view of customer satisfaction, sentiment patterns, product performance, and customer feedback.

The findings can help businesses better understand customer experiences, identify recurring product issues, and support data-driven decision-making.

---

Project Category: Data Analytics
Domain: E-commerce & Customer Reviews
Tools: Python, Pandas, NumPy, Matplotlib, Jupyter Notebook, Power BI
