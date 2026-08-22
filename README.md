# 🚕 Python DS Assignment 2 — Data Visualization

> **Turning Taxi Trip Data into Meaningful Visual Insights 📊**

This project demonstrates **data cleaning, exploratory data analysis (EDA), and data visualization** using Python. The notebook works with Seaborn's built-in **`taxis` dataset** to explore fares, distance, tips, payment methods, and borough-level trip patterns.

---

## 🎯 Project Objective

- 🧹 Handle missing values
- 🔍 Explore the taxi dataset
- 📊 Perform basic statistical analysis
- 📈 Create meaningful visualizations
- 💡 Understand relationships between taxi trip variables
- 🐍 Strengthen practical Python Data Science skills

---

## 📁 Project Files

| File | Purpose |
|---|---|
| 📓 `Python_DS_Assignment_2_Data_Visualization.ipynb` | Complete Python/Colab assignment |
| 📊 `taxis_sample.csv` | Sample taxi records shown in the notebook |
| 📝 `project_notes.txt` | Project summary and analysis notes |
| 📖 `README.md` | GitHub project documentation |

---

## 🛠️ Technologies Used

- 🐍 **Python**
- 🐼 **Pandas**
- 📊 **Matplotlib**
- 🎨 **Seaborn**
- ☁️ **Google Colab / Jupyter Notebook**

---

## 📥 Dataset

The notebook loads the taxi dataset using:

```python
import seaborn as sns

df = sns.load_dataset("taxis")
```

### Dataset Information

- 📌 **Original records:** 6,433
- 📌 **Columns:** 14
- 📌 **Records after removing missing values:** 6,383
- 📌 **Duplicate records:** 0

---

## 🧹 Data Cleaning

The notebook performs the following steps:

- 🔎 Inspect the dataset using `df.info()`
- 📋 Generate descriptive statistics using `df.describe()`
- ❓ Identify missing values using `df.isnull().sum()`
- 📊 Calculate missing-value percentages
- ♻️ Check duplicates using `df.duplicated().sum()`
- 🧽 Remove rows with missing values using `df.dropna()`

### Missing-Value Columns

Missing values were identified in:

- `payment`
- `pickup_zone`
- `dropoff_zone`
- `pickup_borough`
- `dropoff_borough`

---

# 📊 Visualization Section

## 📈 Matplotlib / Pandas Visualizations

### 1️⃣ Line Chart
**Purpose:** Visualize fare over time using the pickup timestamp.

### 2️⃣ Bar Chart
**Purpose:** Show total fare for each pickup borough.

### 3️⃣ Pie Chart
**Purpose:** Show trip distribution by payment method.

### 4️⃣ Histogram
**Purpose:** Visualize the distribution of trip distance.

### 5️⃣ Box Plot
**Purpose:** Compare tip distributions across pickup boroughs.

---

## 🎨 Seaborn Visualizations

### 6️⃣ Count Plot
**Purpose:** Show the number of trips in each pickup borough.

### 7️⃣ Scatter Plot
**Purpose:** Explore the relationship between **distance** and **fare**, with pickup borough used for grouping.

### 8️⃣ Heatmap
**Purpose:** Visualize correlations among numerical variables such as:

- `distance`
- `fare`
- `tip`
- `tolls`
- `total`

### 9️⃣ Pair Plot
**Purpose:** Explore pairwise relationships among:

- `distance`
- `fare`
- `tip`
- `total`

### 🔟 Violin Plot
**Purpose:** Visualize the distribution of fare for each payment method.

---

## 🔑 Important Dataset Columns

| Column | Description |
|---|---|
| `pickup` | Pickup timestamp |
| `dropoff` | Drop-off timestamp |
| `passengers` | Number of passengers |
| `distance` | Trip distance |
| `fare` | Fare amount |
| `tip` | Tip amount |
| `tolls` | Toll amount |
| `total` | Total trip amount |
| `color` | Taxi color |
| `payment` | Payment method |
| `pickup_zone` | Pickup zone |
| `dropoff_zone` | Drop-off zone |
| `pickup_borough` | Pickup borough |
| `dropoff_borough` | Drop-off borough |

---

## 🚀 How to Run the Project

### ▶️ Google Colab

1. Upload the `.ipynb` file to Google Colab.
2. Open the notebook.
3. Run the cells from top to bottom.
4. The taxi dataset will be loaded through Seaborn.

### ▶️ Jupyter Notebook

Install the required libraries:

```bash
pip install pandas matplotlib seaborn
```

Then run:

```bash
jupyter notebook
```

---

## 📂 Recommended GitHub Structure

```text
Python-DS-Assignment-2-Data-Visualization/
│
├── 📓 Python_DS_Assignment_2_Data_Visualization.ipynb
├── 📊 taxis_sample.csv
├── 📝 project_notes.txt
└── 📖 README.md
```

---

## 🌟 Skills Demonstrated

- 🐍 Python Programming
- 🐼 Pandas
- 📊 Matplotlib
- 🎨 Seaborn
- 🧹 Data Cleaning
- 🔎 Exploratory Data Analysis
- 📈 Data Visualization
- 📋 Statistical Analysis
- 💡 Data Interpretation

---

## 🏁 Conclusion

This project demonstrates how **Python Data Science techniques can convert raw taxi trip data into understandable visual insights**.

By cleaning the data and applying multiple visualization techniques, the project explores:

> 🚕 **Trips → Distance → Fare → Tips → Payment → Borough Patterns**

---

## ⭐ Project Highlight

**Python Data Science Assignment 2 — Data Visualization**

> *A practical project for building strong Python, EDA, and visualization skills.* 🚀
