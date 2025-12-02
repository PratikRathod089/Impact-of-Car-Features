<img width="937" height="556" alt="image" src="https://github.com/user-attachments/assets/9462d6da-4089-487b-8603-6062c78e41c2" />

# Automotive Feature & Pricing Analysis

## 1. Project Objective

The automotive industry is evolving rapidly, driven by competition, shifting consumer preferences, and a growing emphasis on fuel efficiency and innovation. This project tackles a critical question for any automaker: **How can we balance satisfying consumer demand with profitability by making the best possible judgments about pricing and product development?**

To address this, this analysis examines the correlation between an automobile's characteristics (like engine power, fuel efficiency, and brand), its market segment, and its price. The goal is to identify which features and segments are most favored by buyers and which generate the most revenue, providing data-driven insights to guide an automaker's product and pricing strategy.

## 2. Tech Stack

*   **Data Analysis & Manipulation:** Microsoft Excel
*   **Data Visualization:** Power BI, Microsoft Excel

## 3. Analysis Performed

1.  **Data Cleaning & Preparation:**
    *   Loaded and cleaned a dataset of **11,199 car models** across **48 different manufacturers**.
    *   Managed missing values and prepared the data for analysis in Excel and Power BI.

2.  **Market Category Analysis:**
    *   Used Pivot Tables and Combo Charts to analyze popularity and model count across different market categories.
    *   **Finding:** "Flex Fuel" vehicles had the highest average popularity (2,175), while "Crossover" was the most frequent market category.

3.  **Feature-Price Relationship:**
    *   Created scatter plots to visualize the positive correlation between a car's **Engine HP** and its **Price (MSRP)**.
    *   Ran regression analysis to quantify this relationship.

4.  **Key Feature Importance (Regression Analysis):**
    *   Identified that **Engine Cylinders** have the strongest positive relationship with price (coefficient: 18,051).
    *   Found that **Number of Doors** has a negative relationship (coefficient: -10,234), suggesting coupes and 2-door models are often priced higher.

5.  **Fuel Efficiency vs. Engine Power:**
    *   Calculated a **correlation coefficient of -0.61** between the number of engine cylinders and highway MPG, quantifying the trade-off between power and fuel economy.

## 4. Key Findings & Insights

*   **Engine Power Drives Price:** A strong, positive correlation was found between a car's engine power (HP) and its price.
*   **Engine Cylinders are a Critical Factor:** Regression analysis revealed that `Engine Cylinders` is one of the most significant predictors of a car's price.
*   **Fuel Efficiency Trade-Off:** The analysis confirms a moderately strong negative correlation (-0.61) between the number of engine cylinders and highway MPG.
*   **Brand & Luxury Impact:** The data shows that luxury and exotic brands like **Bugatti (avg. MSRP $1.7M)**, **Maybach (avg. MSRP $546k)**, and **Rolls-Royce (avg. MSRP $351k)** command the highest prices.

## 5. Repository Structure

*   **/data:** Contains the raw `Car-Features-Data.xlsx` file.
*   **/report:** Includes the final project report `Impact-of-Car-Features.pdf` with detailed methodology and visualizations.
*   **/dashboard:** Contains the Power BI file (`.pbix`) with interactive dashboards.
*   `README.md`: This summary file.

## 6. Conclusion

This project successfully demonstrates how data analysis can translate a complex dataset into clear, actionable business recommendations. The insights on feature importance, market popularity, and pricing trade-offs can empower an automaker to make strategic decisions, optimize its product lineup, and improve overall profitability in a competitive market.

