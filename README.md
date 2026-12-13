# Hotel-booking-data-analysis-Python
An exploratory data analysis (EDA) project on hotel booking data using Python, Pandas, NumPy, Matplotlib, and Seaborn. Analyzes booking trends, cancellations, customer segmentation, lead time, ADR, and guest behavior to uncover actionable business insights and improve hotel operations.


# 🏨 Hotel Booking Data Analysis Using Python

## 📌 Project Overview

This project focuses on Exploratory Data Analysis (EDA) of hotel booking data using Python and its popular data analysis and visualization libraries.

The objective is to analyze hotel booking patterns, customer behavior, cancellation trends, revenue-related factors, and customer segments to generate meaningful business insights and actionable recommendations.

The analysis explores different factors influencing hotel bookings, including lead time, customer type, market segment, distribution channel, special requests, length of stay, and Average Daily Rate (ADR).

## 🎯 Project Objectives

- Perform data cleaning and preprocessing.
- Generate descriptive statistics for numerical and categorical variables.
- Visualize data distributions, patterns, and relationships.
- Analyze booking trends over time.
- Identify and analyze different customer segments.
- Examine booking characteristics and their impact on cancellations and ADR.
- Generate actionable insights to improve hotel operations and customer satisfaction.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Jupyter Notebook | Interactive analysis |

## 📂 Project Structure

```text
hotel-booking-data-analysis/
│
├── data/
│   └── hotel_bookings.csv
│
├── notebooks/
│   └── hotel_booking_analysis.ipynb
│
├── README.md
```

## 📊 Initial Tasks

### 1. Data Cleaning
- Handle missing values.
- Correct inappropriate data types.
- Identify and remove duplicate records.
- Check data consistency and quality.

### 2. Descriptive Statistics
- Generate summary statistics for numerical variables.
- Analyze categorical variables.
- Identify important patterns and distributions.

### 3. Data Visualization
- Create visualizations to understand variable distributions.
- Explore relationships between different variables.
- Identify trends, patterns, and outliers.

### 4. Time Series Analysis
- Analyze booking trends over time.
- Identify monthly and seasonal booking patterns.
- Examine changes in customer booking behavior.

### 5. Segmentation Analysis
- Identify different customer segments.
- Compare booking patterns across customer types.
- Analyze domestic and international guest behavior.

### 6. Booking and Cancellation Analysis
- Examine booking attributes and their relationship with cancellations.
- Analyze the impact of lead time and special requests.
- Investigate ADR across different market segments and distribution channels.

### 7. Actionable Insights
- Identify important business trends.
- Provide recommendations to reduce booking cancellations.
- Suggest strategies to improve revenue and customer satisfaction.

## ❓ Objective Questions

The project aims to answer the following analytical questions:

1. What is the average lead time for bookings that are cancelled versus those that are not cancelled?
2. Which month has the highest number of bookings?
3. What is the distribution of ADR (Average Daily Rate) across different customer types?
4. How many bookings had special requests, and what is the average number of special requests per booking?
5. What is the cancellation rate for each market segment?
6. Which distribution channel has the highest average ADR?
7. What is the correlation between lead time and the length of stay?
8. How many bookings include children and/or babies?
9. What is the average lead time for repeated guests compared to new guests?
10. What is the most common combination of reserved room type and assigned room type?

## 🔍 Subjective Questions

The project also investigates the following business-oriented questions:

1. How does lead time affect the likelihood of booking cancellations?
2. What impact do special requests have on booking cancellations?
3. What trends can be observed in the booking behavior of international guests compared to domestic guests?
4. What is the impact of the day of the week on booking cancellations?
5. What are the most common countries for international guests, and how do their booking patterns compare to domestic guests?

## 📈 Key Areas of Analysis

The analysis focuses on the following business dimensions:

- **Booking Behavior:** Lead time, length of stay, arrival dates, and booking trends.
- **Cancellation Analysis:** Cancellation rates and factors influencing cancellations.
- **Customer Segmentation:** Customer types, repeated guests, and guest origins.
- **Revenue Analysis:** ADR distribution and revenue-related booking patterns.
- **Market Analysis:** Market segments and distribution channels.
- **Customer Experience:** Special requests and guest preferences.

## 💡 Expected Business Insights

The analysis aims to identify:

- Factors associated with higher booking cancellation rates.
- Months with the highest and lowest booking demand.
- Customer segments contributing to hotel bookings and ADR.
- The relationship between lead time and cancellation behavior.
- Booking preferences of domestic and international guests.
- Distribution channels associated with higher average ADR.
- Opportunities to improve customer satisfaction and hotel revenue.

## 🚀 Installation & Usage

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/hotel-booking-data-analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd hotel-booking-data-analysis
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

Alternatively, install the libraries individually:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook available in the `notebooks/` directory to explore the analysis.

## 📦 Requirements

The project uses the following Python libraries:

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

## 📁 Dataset

The project uses a hotel booking dataset containing information about hotel reservations, customer demographics, booking channels, arrival dates, cancellations, room types, special requests, and Average Daily Rate (ADR).

The dataset should be placed inside the `data/` directory.

## 👨‍💻 Author

**SUSHANT MEHTA**

Aspiring Data Analyst | Python | SQL | Data Analysis | Data Visualization

## ⭐ Acknowledgements

This project is developed for learning and practical application of Exploratory Data Analysis (EDA), Python programming, and data visualization techniques.

If you find this project useful, feel free to ⭐ the repository!

---

**Keywords:** Python, Pandas, NumPy, Matplotlib, Seaborn, Exploratory Data Analysis, EDA, Hotel Booking Analysis, Data Analytics, Data Visualization, Customer Segmentation, Business Insights.
