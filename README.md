📊 Blinkit Sales Data Analysis

This project analyzes Blinkit’s sales dataset to understand key factors influencing revenue, customer behavior, and outlet performance. The notebook performs full data cleaning, exploration, visualization, and insight extraction.

📁 Project Structure
├── Blinkit_Analysis.ipynb     # Jupyter Notebook with full analysis & plots
├── data/
│   └── Blinkit.csv            # Dataset used for analysis
└── README.md

🎯 Objectives

Import and clean the dataset

Perform exploratory data analysis (EDA)

Visualize distributions and relationships

Identify patterns affecting sales

Generate insights based on data-driven evidence

🛠️ Steps Performed in the Analysis
1. Data Import

Loaded the CSV file using Pandas

Inspected dataset shape, column types, and basic stats

2. Data Cleaning

Checked for missing values

Normalized categorical column names

Removed inconsistencies in labels (e.g., Fat Content categories)

Converted datatypes where needed

3. Exploratory Data Analysis

The notebook includes visualizations for:

Distribution Plots

Item MRP

Item Outlet Sales

Category Distribution

Item Type

Fat Content

Outlet Size

Outlet Location Tier

Relationship Plots

MRP vs Sales

Outlet Size vs Sales

Outlet Location vs Sales

Correlation Heatmap

Shows how numerical variables relate to each other.

📈 Key Insights Discovered
1. Item MRP Strongly Drives Sales

Higher MRP items generate higher revenue.
MRP vs Sales scatterplot shows a clear positive trend.

2. Fat Content Influences Purchases

Low Fat items have higher sales

Regular Fat performs moderately

Other categories show weak or inconsistent sales

3. Some Item Types Perform Much Better

Top-selling categories:

Fruits & Vegetables

Snack Foods

Dairy

Low-performing categories:

Seafood

Hard Drinks

Breakfast items

4. Larger Outlets Generate Higher Sales

Sales increase from Small → Medium → Large outlet sizes.

5. Urban (Tier 1) Locations Perform Best

Higher buyer activity and stronger sales compared to Tier 2 & Tier 3.

6. Heatmap Confirms MRP Is the Strongest Numerical Driver

Other variables have weak correlations, meaning they do not significantly impact sales on their own.

▶️ How to Run the Notebook

Install dependencies:

pip install pandas numpy matplotlib seaborn


Run the notebook:

jupyter notebook Blinkit_Analysis.ipynb

🧩 Conclusion

The analysis reveals that MRP, Item Category, Fat Content, Outlet Size, and Outlet Location Tier are the main drivers of Blinkit’s sales performance.
These insights can inform pricing strategy, product selection, and outlet development planning.
