Restaurant Ratings & Geospatial Proximity Finder (Power BI)

An interactive 3-page Business Intelligence dashboard built in Microsoft Power BI that analyzes restaurant satisfaction, compares consumer cuisine demand against market supply, and features a custom-engineered Geospatial Proximity Finder to locate the closest restaurant from any selected zip code.

Project Overview & Business Problem

Restaurant owners and diners face two core challenges: understanding what drives customer ratings across price tiers and demographics, and identifying the closest dining options based on geographic location.
Using the multi-table Restaurant Ratings dataset (84 restaurants, 138 consumers, and 921 reviews), this project transforms raw relational tables and GPS coordinates into an actionable decision-support tool.

Dashboard Architecture (3 Interactive Pages)


Page 1: Restaurant Ratings & Market Overview

• Executive KPIs: Tracks Total Restaurants (84), Total Reviews (921), Total Consumers (138), Average Overall Rating (1.21), and Average Food Rating (1.21).
• Cuisine & Price Performance: Compares Top 10 most-reviewed cuisines by rating (highlighting top performers like International at 1.51 and Cafeteria at 1.47) alongside overall vs. food ratings across Low, Medium, and High price tiers.
• Interactive Leaderboard: Ranked restaurant directory with dynamic City and Price tile slicers.

Page 2: Consumer Demographics & Cuisine Demand

• Customer Segmentation: Breaks down consumer distribution by age group (identifying Young Adults as 89.13% of the diner base) and evaluates how Drink_Level and Budget influence rating behavior.
• Supply vs. Demand Gap Analysis: Compares Preferred_Cuisine demand against restaurant_cuisines supply—revealing market opportunities where consumer interest outpaces local availability (and oversupplied categories like Bar).

Page 3: Geospatial Proximity & Nearest Restaurant Finder (Custom Feature)

• Dynamic Distance Engine: Engineered from scratch using raw Latitude and Longitude coordinates—not present in the original dataset.
• Interactive Map & Ranked Table: Selecting any target Zip_Code (with optional Cuisine and Price filters) updates the Nearest Restaurant KPI card, calculates the exact Minimum Distance (km), zooms an interactive map pin onto the closest venue, and ranks all alternatives from nearest to farthest.

Technical Implementation


1. Data Cleaning & Imputation (Power Query M)

• Nearest-Neighbor Coordinate Imputation: Several restaurants in the raw dataset contained null values for Zip_Code. Rather than discarding valid records or applying inaccurate city-wide defaults, missing zip codes were imputed in Power Query by matching each incomplete row to the nearest restaurant with a known zip code using Euclidean GPS distance.
• Null Handling: Filtered and standardized missing Budget values in the consumers table for clean slicer behavior.

2. Data Modeling

• Built a multi-table relational schema connecting restaurants, ratings, consumers, consumer_preferences, and restaurant_cuisines (configuring bidirectional cross-filtering where needed for cuisine-level aggregation).
• Added a disconnected summary parameter table (ZipCode_Slicer) storing unique zip codes and their centroid coordinates (AVERAGE latitude and longitude) to enable non-filtering what-if distance calculations.

3. Key DAX Measures


Haversine Distance Calculation (km)

dax
Distance (km) = 
VAR TargetLat = SELECTEDVALUE('ZipCode_Slicer'[Zip_Lat])
VAR TargetLon = SELECTEDVALUE('ZipCode_Slicer'[Zip_Lon])
VAR RestLat = SELECTEDVALUE('restaurants'[Latitude])
VAR RestLon = SELECTEDVALUE('restaurants'[Longitude])

VAR EarthRadius = 6371
VAR LatDiff = RADIANS(RestLat - TargetLat)
VAR LonDiff = RADIANS(RestLon - TargetLon)

VAR a = 
    POWER(SIN(LatDiff / 2), 2) + 
    COS(RADIANS(TargetLat)) * COS(RADIANS(RestLat)) * POWER(SIN(LonDiff / 2), 2)

RETURN
    IF(
        ISBLANK(TargetLat) || ISBLANK(RestLat),
        BLANK(),
        2 * EarthRadius * ASIN(SQRT(a))
    )
Use code with caution.

Minimum Distance & Map Visual Filter

dax
Min Distance (km) = 
MINX(
    ALL('restaurants'),
    [Distance (km)]
)

Is Nearest Restaurant = 
VAR MinDist = [Min Distance (km)]
VAR CurrentDist = [Distance (km)]
RETURN
    IF(
        NOT(ISBLANK(MinDist)) && CurrentDist = MinDist,
        1,
        0
    )

  Nearest Restaurant = 
VAR MinDist = [Min Distance (km)]
RETURN
    CALCULATE(
        SELECTEDVALUE('restaurants'[Name]),
        FILTER(
            ALL('restaurants'),
            [Distance (km)] = MinDist
        )
    )

 ZipCode_Slicer Table Dax

ZipCode_Slicer = 
SUMMARIZE(
    'restaurants',
    'restaurants'[Zip_Code],
    "Zip_Lat", AVERAGE('restaurants'[Latitude]),
    "Zip_Lon", AVERAGE('restaurants'[Longitude])
)

Some Other Dax 

total restaurant = DISTINCTCOUNT(restaurants[Restaurant_ID])

Total Reviews = COUNTROWS('ratings')

Overall_customer_ratings = SWITCH(True(),ratings[Overall_Rating]=0,"bad",ratings[Overall_Rating]=1,"good","very good")



    
    
Use code with caution.

Screenshots


Page 1: Consumer Demographics & Demand


Page 2: Executive Overview & Restaurant Performance


Page 3: Nearest Restaurant Finder	


How to Explore This Project

1. Download Restaurant_Ratings_Geospatial.pbix from this repository.
2. Open it in Microsoft Power BI Desktop (free).
3. Navigate to Page 3 (Nearest Restaurant Finder), select any zip code from the left slicer (e.g., 62000), and filter by Cuisine or Price to locate the closest restaurant in real time.
