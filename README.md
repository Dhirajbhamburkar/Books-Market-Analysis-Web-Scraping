# 📚 Books Market Analysis – Web Scraping & Exploratory Data Analysis


## 📌 Project Overview

**Books Market Analysis** is an end-to-end data analytics project focused on collecting, cleaning, analyzing, and interpreting book-related data from [Books to Scrape](https://books.toscrape.com/).

The project uses Python-based web scraping techniques to collect information about books, followed by data cleaning, Regex operations, feature engineering, and Exploratory Data Analysis (EDA).

The primary objective is to identify pricing patterns, rating distributions, category-wise trends, and useful business insights from the collected dataset.

## 🎯 Project Objectives

- Extract book information from a website using Python.
- Understand and implement web scraping using Requests and BeautifulSoup.
- Clean and transform raw data using Pandas and Regex.
- Handle missing values, duplicates, and data types.
- Create new features to improve analytical understanding.
- Perform Univariate, Bivariate, and Multivariate Analysis.
- Develop visualizations to identify patterns and trends.
- Answer business questions and provide actionable recommendations.

## 🌐 Data Source

**Website:** [Books to Scrape](https://books.toscrape.com/)

The website provides book-related information and is designed for practicing web scraping.

### Dataset Information

| Attribute | Details |
|---|---|
| Total records | 1,000 books |
| Original columns | 6 |
| Cleaned columns | 9 |
| Categories | 50 |
| Missing values in cleaned dataset | 0 |
| Duplicate book URLs | 0 |

### Original Dataset Columns

| Column | Description |
|---|---|
| Book_Title | Name of the book |
| Price | Book price |
| Rating | Book rating |
| Availability | Stock availability status |
| Category | Book category |
| Book_URL | Individual book webpage URL |

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Requests | Sending HTTP requests |
| BeautifulSoup | Parsing HTML and extracting website data |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Regex (`re`) | Text cleaning and pattern matching |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development and analysis environment |

## 🔍 Project Workflow

### 1. Website Inspection

- Inspected the website structure.
- Identified the HTML tags and attributes containing book information.
- Understood the page layout and pagination structure.

### 2. Web Scraping

Used Requests and BeautifulSoup to extract information from the website.

**Information collected:**
- Book titles
- Prices
- Ratings
- Availability
- Categories
- Individual book URLs

Implemented pagination to collect all 1,000 book records.

### 3. Data Collection and Storage

- Stored the extracted information in a Pandas DataFrame.
- Exported the raw dataset into CSV format.
- Saved the collected data for further analysis.

### 4. Data Cleaning and Preprocessing

Performed the following cleaning operations:

- Checked for missing values.
- Identified and handled duplicate records.
- Cleaned text formatting and unwanted spaces.
- Used Regex for text cleaning and pattern matching.
- Converted columns into appropriate data types.
- Standardized the dataset for analysis.

**Cleaning result:** The cleaned dataset contains 1,000 records with no missing values and no duplicate book URLs.

### 5. Feature Engineering

Created three additional columns to support deeper analysis.

| New Feature | Description |
|---|---|
| Price_Category | Classifies books into Low Price, Medium Price, and High Price |
| Rating_Category | Classifies ratings into Low Rating, Average Rating, and High Rating |
| Availability_Flag | Converts availability into a numerical indicator: 1 for In Stock and 0 for Out Of Stock |

**Final dataset:** 1,000 rows × 9 columns.

### 6. Exploratory Data Analysis (EDA)

Performed three major types of analysis.

**A. Univariate Analysis**
- Book price distribution
- Rating distribution
- Category distribution
- Availability distribution
- Price category distribution

**B. Bivariate Analysis**
- Average price by category
- Price versus rating
- Average rating by category

**C. Multivariate Analysis**
- Relationship between category, price, and rating
- Rating distribution across price categories

### 7. Data Visualization

Created visualizations using Matplotlib and Seaborn, including:

1. Book price distribution histogram
2. Rating distribution chart
3. Category-wise book count chart
4. Average price by category
5. Price versus rating analysis
6. Average rating by category
7. Category, price, and rating scatter plot
8. Rating distribution by price category
9. Availability distribution
10. Price category distribution

## 📊 Key Analysis Results

### 1. Price Analysis

| Metric | Result |
|---|---:|
| Average book price | 35.07 |
| Minimum book price | 10.00 |
| Maximum book price | 59.99 |

*Prices are reported in the units displayed by the source website.*

### 2. Category Analysis

The dataset contains 50 different book categories.

| Category | Number of Books |
|---|---:|
| Default | 152 |
| Nonfiction | 110 |
| Sequential Art | 75 |

- Default is the most frequent category.
- Nonfiction is the second most frequent category.
- Sequential Art is the third most frequent category.

The category names were verified against the original website's breadcrumbs and retained as source data.

### 3. Category-wise Price Analysis

- **Highest average price:** Suspense
- **Lowest average price:** Crime

### 4. Rating Analysis

| Rating | Number of Books |
|---|---:|
| 1 Star | 226 |
| 2 Stars | 196 |
| 3 Stars | 203 |
| 4 Stars | 179 |
| 5 Stars | 196 |

One-star ratings were the most frequent, while four-star ratings were the least frequent.

### 5. Category-wise Rating Analysis

- Highest average rating: Erotica, Adult Fiction, and Novels (5.00 each).
- Lowest average rating: Crime, Cultural, Paranormal, and Short Stories (1.00 each).

These category averages should be interpreted carefully because some categories may contain relatively few books.

### 6. Price Category Analysis

| Price Category | Number of Books |
|---|---:|
| Low Price | 334 |
| Medium Price | 333 |
| High Price | 333 |

The three price groups contain nearly equal numbers of books because quantile-based grouping was used.

### 7. Availability Analysis

| Availability | Number of Books |
|---|---:|
| In Stock | 1,000 |
| Out Of Stock | 0 |

All books in the collected dataset were listed as In Stock.

## 💡 Key Business Insights

1. The average book price is 35.07, with prices ranging from 10.00 to 59.99.
2. Book distribution is uneven across categories, with Default containing the highest number of records.
3. Suspense has the highest average book price, while Crime has the lowest.
4. One-star ratings are the most frequently observed rating, with 226 books.
5. Erotica, Adult Fiction, and Novels have the highest category-wise average ratings of 5.00.
6. Crime, Cultural, Paranormal, and Short Stories have the lowest category-wise average ratings of 1.00.
7. Low, Medium, and High Price groups contain almost equal numbers of books.
8. All 1,000 collected books are listed as In Stock, so the dataset does not provide stock-status variation for comparison.

## 📌 Business Recommendations

1. **Pricing Strategy:** Review pricing patterns across categories, particularly Suspense and Crime, to understand category-wise price differences.
2. **Category Planning:** Consider category-level demand and book availability when planning inventory and product selection.
3. **Rating-Based Evaluation:** Use customer ratings as one input when evaluating book quality and customer satisfaction.
4. **Further Data Collection:** Collect additional datasets over time to study price changes, stock variations, and category trends.
5. **Improve Analytical Coverage:** Include additional variables such as publication year, author, sales, and customer reviews for deeper market analysis.

## ⚠️ Limitations

- The analysis is based on a snapshot of the website's available data.
- All collected books were listed as In Stock, limiting stock-status comparisons.
- Category-wise rating averages may be influenced by small category sample sizes.
- The analysis focuses on prices, ratings, categories, and availability; it does not include actual sales or customer behavior data.

## 🚀 Future Improvements

- Automate periodic data collection.
- Track book price changes over time.
- Collect additional book attributes.
- Expand the analysis using sales and customer-review data.
- Develop an interactive dashboard using Power BI, Tableau, or Plotly.

## 🎓 Skills Demonstrated

`Python` `Web Scraping` `Requests` `BeautifulSoup` `Regex` `Pandas` `NumPy` `Data Cleaning` `Feature Engineering` `EDA` `Data Visualization` `Business Insights`

## 🙌 Conclusion

This project provided practical experience in the complete data analytics workflow, from extracting raw website data to cleaning, transforming, visualizing, and interpreting it.

It demonstrates how Python can be used to turn raw web data into meaningful insights that support data-driven decision-making.

**Thank you for visiting my project!**

If you find this project useful, feel free to ⭐ the repository.
