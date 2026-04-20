
Restaurant Data Analysis Project
Internship Project – Cognifyz Technologies

 Project Overview

This project is part of the Cognifyz Technologies Data Analytics Internship Program (Level 1 , Level 2 & Level 3).

The objective of this project is to perform **Exploratory Data Analysis (EDA)** on a restaurant dataset containing 9,551 records and extract meaningful business insights.

The project covers:

* Data Cleaning
* Cuisine Analysis
* City Analysis
* Price Distribution
* Online Delivery Insights
* Rating Distribution
* Cuisine Combination Analysis
* Geographic Visualization
* Restaurant Chain Analysis

Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Folium (for Interactive Map)
* Jupyter Notebook

Dataset Information

* Total Records: 9551
* Total Columns: 21
* Key Features:

  * Restaurant Name
  * City
  * Country Code
  * Cuisines
  * Price Range
  * Aggregate Rating
  * Votes
  * Online Delivery
  * Latitude & Longitude

--Level 1 – Data Analysis Tasks

-Task 1: Top Cuisines

Identified top 3 cuisines:

  * North Indian
  * North Indian & Chinese
  * Fast Food
Calculated percentage contribution.

- Task 2: City Analysis

* City with highest restaurants: New Delhi
* Calculated average rating per city.
* Identified city with highest average rating.

- Task 3: Price Range Distribution

* Created histogram for price ranges.
* Found majority restaurants fall under Budget Category (Price Range 1).

-Task 4: Online Delivery Analysis

* 25.66% restaurants offer online delivery.
* Restaurants with online delivery have higher average ratings.

--Level 2 – Advanced Analysis Tasks

-Task 1: Rating Distribution

* Visualized aggregate rating distribution.
* Average votes received: 156.90
* Identified common rating ranges.

- Task 2: Cuisine Combination Analysis

* Most common combinations:

  * North Indian
  * Chinese & North Indian
  * Mughlai & North Indian
* Some combinations have ratings as high as 4.9.


-Task 3: Geographic Analysis

* Plotted restaurant locations using **Folium Map**
* Generated interactive file:

  * restaurant_map.html

-Task 4: Restaurant Chain Analysis

Identified popular chains:

  * Cafe Coffee Day
  * Domino's Pizza
  * Subway
  * McDonald's
  Analyzed chain ratings and popularity.

--Level 3 – Advanced Data Analysis & Business Insights

-Task 1: Correlation Analysis


Moderate positive correlation between Votes and Aggregate Rating
Slight relationship between Price Range and Rating
Higher engagement (votes) often indicates better popularity

-Task 2: Price vs Rating Impact

Mid-range restaurants (Price Range 2 & 3) often perform better
Highest price range does not always guarantee highest rating

- Task 3: Advanced Online Delivery Impact

Restaurants offering online delivery receive:
Higher votes
Higher average ratings
Online presence increases customer engagement

-Task 4: Top Performing Restaurants

Highly rated restaurants usually:
Belong to premium or specialty cuisine categories
Have strong customer engagement
Located in metro cities

-Task 5: Customer Popularity Score (Custom Metric)

Formula Example:

Popularity Score =
(Aggregate Rating × 0.6) + (Normalized Votes × 0.4)

Rank restaurants fairly
Identify hidden high-performing restaurants
Support business expansion decisions


How to Run the Project
git clone https://github.com/Deepaesh-R/restaurant-data-analysis.git
Install Required Libraries
pip install pandas numpy matplotlib seaborn folium

Run Jupyter Notebook
jupyter notebook




