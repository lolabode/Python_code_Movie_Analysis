# Python_code_Movie_Analysis
Features of the Code:

1. Data Cleaning:
   -  Handles duplicates and missing values
   - Adds new columns for better analysis (e.g., Month, Year).


2. Analysis Performed:
 - Correlation of Budget and Revenue
 - Movie Release Trends.
 - Top-performing Genres.
 - Ratings distribution


3. Visualizations:
   - Bar plot for movie popularity level.
   - Line plot for trends of movies released over the years.
   - Scatter plot for Correlation between Ratings and Popularity.
   - Heatmap for correlation between Budget, Revenue, and Profit.

---


# Movie Analysis Project

## Overview
This Python script analyzes sales data to uncover trends and insights. It includes:
- Data cleaning and preprocessing.
- Exploratory data analysis (EDA) to find yearly movie release trends.
- Identification of top-selling Genre.
- Visualizations for better understanding.

## Features
- Handles missing and duplicate data.
- Adds new columns for enhanced analysis (e.g., Month, Year).
- Provides insights into yearly and monthly trends and top-performing Genres.

## Requirements
- Python 3.x
- Libraries: `pandas`, `matplotlib`, `seaborn`, `numpy`, `scipy`.

## Findings

### Budget vs Revenue (Correlation: 0.61)
Movies with bigger budgets generally bring in more revenue, but the relationship isn’t that straightforward. Some blockbusters performed poorly despite massive spending, while a few low-budget films managed to do really well. I also noticed a handful of outliers where movies earned way more revenue than expected compared to their budgets.

### Revenue vs Profit (Correlation: 0.92)
Not surprising, revenue and profit go hand in hand. The stronger a movie performs at the box office, the more profit it tends to generate.

### Movie Release Trends
From the early 2000s, movie releases took off and peaked around 2010–2012 with over 150 films released in a year. After that, releases dropped sharply but started picking up again slightly around 2015.

### Top Genres
Drama leads the pack with the highest number of releases (535), followed by Action (425) and Comedy (415). On the other end, Adventure had the lowest count (297), possibly because of higher production costs and niche audiences.

### Ratings Distribution
Most movies sit between a rating of 5.5 and 7.5, with the peak around 6 – 6.5. Very few are complete flops (below 4) or outstanding hits (above 8).

### Ratings vs Popularity
A lot of movies with average ratings (5–7) tend to have lower popularity, but there are exceptions where a film becomes highly popular despite not having the best ratings.

---

## Insights

- Bigger budgets don’t always mean bigger profits. Some cost-efficient, smaller films make impressive profits, while some heavily funded blockbusters underperform.

- Revenue is the key driver of profit and not the budget, while the budget has only a moderate influence. Studios should not rely solely on high budgets but focus on maximizing revenue streams.

- Movie releases surged in the 2000s. This could be linked to advances in digital production, the rise of global film industries, and easier distribution through streaming. The dip after 2012 may reflect market saturation and shifting audience attention to social media.

- Drama dominates the industry. It appeals to a wide audience, while genres like Adventure might be a riskier investment due to cost and audience appeal.

- Ratings: The histogram indicates that most movies are perceived as average to slightly above average by audiences, suggesting that exceptional hits (very high ratings) and outright flops (very low ratings) are relatively rare.

- The correlation between Ratings and Popularity suggests that high ratings do not always guarantee high popularity, and vice versa. Popularity may be driven more by factors such as marketing, franchise recognition, or star power, while ratings reflect audience/critic perception of quality.
