# Google Play Store App Analysis (Looker Studio)

Hi, I am **Manisha Mali**. This is my data analytics project on Google Play Store apps, based on the case study "App Insights Unlocked". I had done this project in Power BI before, so this time I tried the same analysis in Looker Studio.

**Live dashboard:** [Click here to view](https://datastudio.google.com/s/n8b1Q6BSuSY)


## About the Project

The idea is that I am a data analyst at a company that makes mobile apps. Using Google Play Store data, I had to find out what makes an app successful, what users like and dislike, and how the company can use this to build better apps.

I picked Looker Studio for this one because I had only used Power BI till now and wanted to learn another tool. I also wanted to check if my results would match in both tools, and they did.


## Requirements

1. Clean the data (missing values, duplicates, wrong data types, text and date formatting)
2. Answer 25 business questions given in the case study (10 basic, 10 medium, 5 advanced)
3. Do sentiment analysis on user reviews
4. Build dashboards and share insights and recommendations

**Dataset:** Google Play Store Apps from Kaggle (https://www.kaggle.com/datasets/lava18/google-play-store-apps)
1. googleplaystore.csv : 10,841 apps
2. googleplaystore_user_reviews.csv : 64,295 reviews


## Tools and Technologies

1. Looker Studio (dashboards, calculated fields, filters, blending)
2. Microsoft Excel and Power Query (data cleaning)
3. Google Sheets (data source for the dashboard)


## Process

**1. Cleaning the apps data (Excel)**
I removed 483 duplicate rows and one broken row where the values had shifted columns. Missing ratings were saved as the text "NaN", so I changed them to blanks and then filled them with the median rating of each category in a separate column.

**2. Cleaning the reviews data (Power Query)**
I removed 26,863 empty reviews and the duplicate rows. In the end I had 29,692 reviews from 865 apps.

**3. Calculated fields (Looker Studio)**
I converted installs, size and price into numbers and made groups like size range, install range and rating group. I also tagged reviews into themes like bugs, ads and price using keywords.

**4. Blending**
I joined the reviews with the apps data so I could check sentiment by category and rating. This was the most challenging part of the project. Some app names had special characters in one file but not in the other, so around 70 apps were not matching and the results were incorrect. To fix this, I created a new field that removes spaces and special characters from the names before joining. I also found that Looker Studio was connected to an older copy of my Excel file, and reconnecting it to the correct file fixed the remaining issues. Later, the blended chart kept showing a system error on the public link, so I saved the joined results as a small summary table in Google Sheets and built the two charts from that table instead. The numbers stayed the same.

**5. Dashboards**
I made 4 pages with navigation buttons and filters on each page.

<img src="Overview.png" width="49%"> <img src="Performance%20Drivers.png" width="49%">
<img src="Advanced%20Insights.png" width="49%"> <img src="User%20Sentiment.png" width="49%">


## Insights

1. The average app rating is 4.19 and 92.6% of apps are free.
2. More installs does not mean a better rating. The correlation is only 0.05.
3. Events, Education and Art & Design have the best ratings. Dating apps have the lowest (3.97).
4. Paid apps above $50 get a lower rating (3.91) compared to cheaper apps (around 4.2 to 4.3).
5. Bigger apps usually have more installs, mostly because they are games and popular brands.
6. Apps with 100M+ installs have the highest average rating (4.39).
7. 64% of reviews are positive. Apps rated 4.5 and above get 70% positive reviews, but apps below 4.0 get only 53%.
8. Ads and bugs are the main complaints. About one third of these reviews are negative.
9. Games get the most negative reviews (35%) and Health & Fitness apps get the most positive (78%).


## Recommendations

**For the company**
1. Fix bugs and crashes first, since these are the most common complaints.
2. Reduce intrusive ads or give an ad free option.
3. Keep apps free and earn through in app purchases instead of a high price.
4. Look at categories like Education and Health & Fitness, where users are happier.
5. Keep updating apps regularly and track review sentiment, not just star ratings.

**Improvements for this project**
1. Use an NLP model for review themes instead of keywords.
2. Use exact installs and full update history if available.
3. Use BigQuery for bigger data (I moved from Excel to Google Sheets to fix public sharing errors).


Thanks for checking out my project!


## Author

**Manisha Mali**

LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129)
