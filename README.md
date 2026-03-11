# Tesla & GameStop Stock Analysis

This project analyzes historical stock data and revenue information for **Tesla (TSLA)** and **GameStop (GME)** using Python. The goal of this project is to explore stock price trends and visualize how the companies' financial performance relates to their market behavior.

---

# Project Overview

Stock market data can provide valuable insights into company performance and investor behavior.
In this project, historical stock price data and revenue data are analyzed and visualized to observe trends for Tesla and GameStop.

The project includes:

* Downloading stock data using the yfinance API
* Creating revenue datasets
* Data preprocessing using pandas
* Visualizing stock price trends using matplotlib

---

# Dataset

Stock data was collected using the **yfinance** Python library.

Companies analyzed:

* Tesla (TSLA)
* GameStop (GME)

Revenue data was manually structured into pandas DataFrames for analysis.

---

# Project Workflow

### 1. Install Required Libraries

The following libraries were used:

```python
pip install yfinance
pip install bs4
```

---

### 2. Import Libraries

Key libraries used in this project:

* pandas
* yfinance
* matplotlib
* BeautifulSoup
* requests

---

### 3. Collect Stock Data

Historical stock data was retrieved using the yfinance API.

Example:

```python
tesla = yf.Ticker("TSLA")
tesla_data = tesla.history(period="max")
```

The same approach was used to collect GameStop stock data.

---

### 4. Revenue Data Preparation

Revenue data for both companies was organized into pandas DataFrames for analysis.

Example structure:

| Date       | Revenue     |
| ---------- | ----------- |
| 2024-12-31 | 25167000000 |
| 2024-09-30 | 23350000000 |

---

### 5. Data Visualization

Stock prices were visualized using line charts to observe historical trends.

Example visualization:

```python
tesla_data.plot(x="Date", y="Close")
```

Charts generated:

* Tesla stock price trend
* GameStop stock price trend

---

# Results

The analysis shows the historical stock price movements of Tesla and GameStop.
Visualizations highlight trends and fluctuations in stock prices over time, helping to understand how the market values these companies.

---

# Technologies Used

* Python
* Pandas
* Matplotlib
* yfinance
* BeautifulSoup
* Jupyter Notebook / Google Colab

---

# How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Tesla-GameStop-Stock-Analysis.git
```

2. Install required libraries

```bash
pip install -r requirements.txt
```

3. Run the notebook

```bash
jupyter notebook
```

---

# Author

Silvy Putri Hanafi
Data Analysis Portfolio Project
