# Robert Schopf
Data & Business Analyst | Data Quality, KPIs & Reporting

Hi, I'm Robert. I work at the intersection of data, business logic and everyday operations. Over the past ten years, I have worked across operations, commercial controlling and business analysis, helping teams clean up inconsistent data, check where numbers do not line up and build reporting that people actually use in their daily decisions.

Because I started on the operational and budget side, I look at data through a practical lens: a query, model or dashboard is only useful if the underlying definitions are clear and the numbers hold up when someone relies on them. I am based in Spain and focus on remote roles around data analysis, reporting, KPI governance and business analysis.

## What I focus on

* **Data analysis and data quality:** Querying, cleaning and reconciling figures across tables and systems so reporting stays consistent.
* **KPIs and performance reporting:** Defining clear metrics, analyzing variances and turning raw datasets into structured views for management and operations.
* **Business and process logic:** Translating business questions into requirements, user stories, process flows and UAT checks between business and technical teams.

## Core tools

* **Data and querying:** SQL (PostgreSQL), Python (pandas, NumPy, scikit-learn)
* **BI and spreadsheets:** Tableau, Power BI, Excel (Power Query), Google Sheets
* **Analysis and delivery:** BPMN process mapping, Jira, UAT and data validation

## Contents

* [Portfolio Projects](#portfolio-projects)
  1. [Unicorn Company: Sales and Profit Analysis](#1-unicorn-company-sales-and-profit-analysis)
  2. [Car Market and Vehicle Specifications Analysis](#2-car-market-and-vehicle-specifications-analysis)
  3. [Vehicle Silhouette Classification (Supervised Learning)](#3-vehicle-silhouette-classification-supervised-learning)
  4. [Vehicle Segmentation and Clustering (Unsupervised Learning)](#4-vehicle-segmentation-and-clustering-unsupervised-learning)
  5. [TravelTide: Customer Segmentation and Rewards Analysis](#5-traveltide-customer-segmentation-and-rewards-analysis)
* [Education and Certificates](#education-and-certificates)
* [Contact](#contact)

---

## Portfolio Projects

### [1. Unicorn Company: Sales and Profit Analysis](https://github.com/robertschopf/unicorn_project)

**Goal**
Explore Unicorn Company's sales, profit and customer data to see which product categories, regions and customer segments actually drive margin, and turn those findings into practical pricing and marketing recommendations.

**Approach**
* Queried and joined customer, order and order detail tables in PostgreSQL, checking data quality and building aggregations and rankings across categories, segments and regions.
* Built calculated fields in Google Sheets (such as unit price and profit margin) alongside pivot checks and conditional formatting to spot outliers and margin patterns.
* Created an interactive Tableau dashboard to summarize sales, profit and segment performance for management review.

**Key Findings**
* Identified the specific regions, product categories and customer segments generating the strongest revenue and profit contribution.
* Highlighted underperforming segments where discount levels were eroding margin.
* Recommended aligning marketing spend and pricing tiers more closely with margin performance rather than pure sales volume.

**Tools and Deliverables**
* **Tools:** PostgreSQL, Google Sheets, Tableau
* **Deliverables:** [Tableau Public Dashboard](https://public.tableau.com/views/Project_Unicorn/UnicornDashboardbyCategoryandSegment?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) | [Google Sheets](https://docs.google.com/spreadsheets/d/12tABKnn91MjVXZ7KtPKL8IDQuw5TvX9Fu8-BQ3351_w/edit?usp=sharing) | [SQL Queries](https://github.com/robertschopf/unicorn_project/blob/main/unicorn_project.sql)

---

### [2. Car Market and Vehicle Specifications Analysis](https://github.com/robertschopf/car_data_analysis)

**Goal**
Clean and explore a multi-year vehicle dataset to understand how technical specifications such as engine power, vehicle size and transmission type relate to market pricing and fuel consumption.

**Approach**
* Standardized text fields, resolved missing values, enforced consistent data types and filtered the dataset to vehicles produced from 1995 onwards using pandas and NumPy.
* Engineered additional comparison metrics, including Total MPG and Price per Horsepower, to evaluate performance relative to cost.
* Ran descriptive statistics, group comparisons and correlation checks with visualizations in Matplotlib and Seaborn.

**Key Findings**
* Higher engine power and larger vehicle classes consistently correlated with higher MSRP.
* Direct-shift transmissions showed stronger fuel efficiency compared to other transmission types in the dataset.
* Vehicle popularity showed very little correlation with MSRP, pointing to distinct price and volume segments.

**Tools and Deliverables**
* **Tools:** Python (pandas, NumPy, Matplotlib, Seaborn)
* **Deliverables:** [Google Colab Notebook](https://colab.research.google.com/drive/1867ErT9_cWf1LzrVDklDDi1wnbPa-sc4?usp=sharing)

---

### [3. Vehicle Silhouette Classification (Supervised Learning)](https://github.com/robertschopf/supervised-machine-learning-project)

**Goal**
Develop and compare classification models that distinguish between three vehicle types (bus, van and car) using geometric features extracted from vehicle silhouettes for the repair shop chain Prospect Auto.

**Approach**
* Performed exploratory data analysis to check feature distributions, missing values and class separation across the target variable.
* Standardized numerical features and split the data into training and test sets so all features contributed on an equal scale.
* Trained and compared multiple classification algorithms in scikit-learn, including Random Forest, Support Vector Machines (SVM) and Logistic Regression, evaluating them with accuracy, precision, recall, F1 score and confusion matrices.

**Key Findings**
* Geometric features such as compactness, circularity and elongatedness separated buses clearly from vans and cars.
* Random Forest and SVM achieved the strongest overall classification performance on unseen test data.
* Distinguishing between cars and vans proved more challenging than identifying buses due to overlapping silhouette proportions.

**Tools and Deliverables**
* **Tools:** Python (pandas, NumPy, scikit-learn, Matplotlib, Seaborn)
* **Deliverables:** [Google Colab Notebook](https://colab.research.google.com/drive/1A2FYZacpN4Ck65cxiW-7rqkyu40NLjad?usp=sharing)

---

### 4. [4. Vehicle Segmentation and Clustering (Unsupervised Learning)](https://github.com/robertschopf/unsupervised-machine-learning-project)

**Goal**
Test whether the same vehicle silhouette dataset can be grouped into meaningful clusters without using class labels, and compare unsupervised clustering performance against the supervised classification baseline.

**Approach**
* Standardized the 18 numerical silhouette features and applied Principal Component Analysis (PCA) to reduce dimensionality while keeping over 80% of the total variance.
* Tested clustering approaches including k-Means and DBSCAN on the reduced feature space.
* Evaluated cluster separation and label alignment using Silhouette Score, Davies-Bouldin Index, Adjusted Rand Index and Normalized Mutual Information.

**Key Findings**
* PCA reduced the dataset from 18 features down to 5 to 7 principal components while retaining more than 80% of variance.
* k-Means identified three main groupings that aligned well with buses, while vans and cars overlapped noticeably.
* Unsupervised clustering reached only moderate agreement with true vehicle classes, confirming that supervised learning is much better suited when labeled training data is available.

**Tools and Deliverables**
* **Tools:** Python (pandas, NumPy, scikit-learn, Matplotlib, Seaborn)
* **Deliverables:** [Google Colab Notebook](https://colab.research.google.com/drive/1EABV4jp1dG4RxKrkk-lXS52O7f1pIXlk?usp=sharing)

---

### [5. TravelTide: Customer Segmentation and Rewards Analysis](https://github.com/robertschopf/masteryProject_traveltide)

**Goal**
Analyze customer booking and platform behavior for TravelTide to design a targeted rewards structure that improves retention and repeat bookings.

**Approach**
* Cleaned and aggregated user activity, booking history and cancellation behavior in Python (pandas, scikit-learn).
* Segmented customers based on booking frequency, price sensitivity and cancellation patterns.
* Matched each segment with tailored reward perks and built a Tableau dashboard and presentation view to explain the segment logic.

**Key Findings**
* Distinct customer groups showed clear preferences: price-sensitive users responded best to flight discounts, frequent travelers valued hotel perks such as free upgrades, and users with higher cancellation rates benefited most from waived cancellation fees.
* Assigning rewards by segment created a clearer, more targeted retention logic than offering uniform perks across all users.

**Tools and Deliverables**
* **Tools:** Python (pandas, scikit-learn), Tableau
* **Deliverables:** [Tableau Public Dashboard](https://public.tableau.com/app/profile/robert.schopf/viz/MasterProject-TravelTide-RS/TravelTideRewardsProgramLeveragingCustomerDataforPersonalizedPerks) | [Tableau Public Presentation Dashboard](https://public.tableau.com/app/profile/robert.schopf/viz/MasterProject-Presentation-TravelTide-RS/TravelTidepresentation) | [Google Colab Notebook](https://colab.research.google.com/drive/16pukAUnjZQ2kKL2zRD7BLIN_jfxlfwkL?usp=sharing)

---

## Education and Certificates

* **Data Analytics Traineeship (1,440 hours)**, Masterschool (completed)
* **B.A. in Sports Management**, University of Applied Management, Munich
* **Certificates:**
  * Python for Data Analysis (Coursera)
  * [Orientation Course: Data Analytics Track](https://drive.google.com/file/d/11vkK_B9csKjn_FOyv7v_Z_UCsI_KQMZg/view?usp=drive_link) (DataCamp)
  * [Understanding Data Topics Track](https://drive.google.com/file/d/1qvhcz8sTITllCsqOjLB99vNb-H-P51td/view?usp=drive_link) (DataCamp)
  * [Google Sheets Fundamentals Track](https://drive.google.com/file/d/1LdMxsRnTFQ36m7mlNAzBw08siFk2V4P8/view?usp=drive_link) (DataCamp)
  * [Spreadsheets and Tableau Track](https://drive.google.com/file/d/1IW7ZquCQw844ZLEabwcVej5Lzf_3-Wm2/view?usp=drive_link) (DataCamp)
  * [Tableau Fundamentals Track](https://drive.google.com/file/d/1mVSNAcL0POAp2Y2Insk8YFzk5WP7oz2j/view?usp=drive_link) (DataCamp)
  * [SQL Fundamentals Track](https://drive.google.com/file/d/1Bj1DhmFjzjXqNwrwYNeo4uz626IWGfSi/view?usp=drive_link) (DataCamp)

## Contact

If you would like to discuss data analysis, reporting, controlling or business analysis, feel free to connect with me on [LinkedIn](http://www.linkedin.com/in/robertschopf) or send me a message.
