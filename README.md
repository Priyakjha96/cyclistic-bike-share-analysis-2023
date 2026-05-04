Cyclistic Bike Share Analysis (2023)

Overview

This case study analyzes 12 months of historical trip data from Cyclistic, a fictional bike-share company in Chicago. The project aims to solve a key business problem: How do annual members and casual riders use Cyclistic bikes differently? By identifying these distinct behavioral patterns, the analysis provides data-driven recommendations to convert casual riders—who are already familiar with the service—into long-term, annual members to drive sustainable growth.

Tech Stack

Data Warehouse: Google BigQuery (SQL)
Visualization: Tableau Public
Storage: Google Cloud Storage (GCS)
Data Source: Divvy Trip Data (Kaggle/City of Chicago)

Project Workflow

1. Data Processing & Cleaning
With a dataset exceeding several million rows, I utilized BigQuery for its high-performance processing.
Standardization: Converted timestamps to a uniform format.
Data Integrity: Removed records with missing start_station_name or end_station_name.
Validation: Filtered out "false starts" (rides < 60 seconds) and maintenance trips.
Feature Engineering: Created new columns for ride_length and day_of_week.
2. Analysis HighlightsI executed SQL queries to segment user behavior across multiple dimensions:
Temporal: When do users ride? (Hour, Day, Month).
Duration: Who rides longer?
Spatial: Which stations are popular for which user group?

3. Key Insights
   
 Metric                         Member Behavior                            Casual Rider Behavior
 Peak Usage                     Weekdays at 8 AM and 5-6 PMWeekends        afternoon peaks
 Average Ride Duration          Shorter, consistent trips                  Significantly longer trip durations
 Seasonality                    Steady throughout the year                 Massive spikes in Summer (June–Aug)
 Primary Use Case               Commuting to/from work                     Leisure and tourism

Visualizations

The Dashboard
My Tableau dashboard focuses on the "Why" behind the data. It highlights the stark contrast between the routine-driven member and the leisure-focused casual rider.

🔗  (https://public.tableau.com/app/profile/priya.kumari.jha/)

Strategic Recommendations

Based on the data, I propose the following "Conversion" strategies:
The "Weekend Warrior" Membership: Create a lower-tier membership specifically for weekend-only access to capture high-volume casual users.
Summer Seasonal Pass: Market a 3-month "Summer Membership" to students and tourists who contribute to the July/August usage spikes.
Gamification for Commuters: Launch a marketing campaign showing casual riders how much they would save (and calories they'd burn) by switching to a daily membership for their 5 PM trips.

Repository Structure

## 🔹 Repository Structure

    cyclistic-bike-share-analysis-2023/
    │
    ├── sql/
    │   ├── data_cleaning.sql
    │   ├── analysis_queries.sql
    │
    ├── dashboard/
    │   ├── dashboard_preview.png
    │
    └── README.md


Conclusion

This analysis proves that while casual riders are a major revenue source, their usage is highly seasonal and leisure-based. By targeting the weekend and summer peaks with tailored membership products, Cyclistic can stabilize revenue and increase user loyalty.




