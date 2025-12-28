# 🐍 Google Play Store App Analytics - Day 76

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/pandas-1.3%2B-brightgreen)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/plotly-5.0%2B-orange)](https://plotly.com/python/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-yellow)](https://jupyter.org/)

This project focuses on analyzing Google Play Store app data using Pandas and creating interactive visualizations with Plotly.

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Key Learning Points](#-key-learning-points)
- [Usage](#-usage)
- [Data Exploration](#-data-exploration)
- [Contributing](#-contributing)

## 🚀 Project Overview

This project demonstrates data analysis techniques on Google Play Store app data, including data cleaning, exploration, and visualization. The analysis provides insights into app ratings, categories, sizes, and more.

## 🛠 Getting Started

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook
- Required Python packages: pandas, numpy, plotly

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd Day-76
   ```

2. **Set up a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

## 📁 Project Structure

```
Day 76/
├── Google_Play_Store_App_Analytics.ipynb  # Jupyter notebook with the analysis
├── apps.csv                              # Dataset containing Google Play Store app information
├── requirements.txt                      # Project dependencies
└── README.md                             # This file
```

## 🎯 Key Learning Points

### Data Exploration
- Use `.sample()` to pull random samples from a DataFrame
- Explore data with `.head()`, `.tail()`, `.shape`, and `.columns`
- Check data types and basic statistics with `.info()` and `.describe()`

### Data Cleaning
- Identify and handle duplicate entries with `.duplicated()` and `.drop_duplicates()`
- Convert string/object data types to numeric with `.to_numeric()`
- Handle missing values and clean data for analysis

### Data Visualization with Plotly
- Create beautiful pie and donut charts
- Generate interactive bar charts
- Create box plots for distribution analysis
- Build scatter plots for relationship visualization

### Data Analysis
- Calculate various statistics and aggregations
- Perform categorical analysis
- Derive insights from app categories, ratings, and sizes

## 💻 Usage

1. Install the required packages:
   ```bash
   pip install pandas numpy plotly jupyter
   ```

2. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Google_Play_Store_App_Analytics.ipynb
   ```

3. Run the cells sequentially to see the analysis:
   - Data loading and initial exploration
   - Data cleaning and preprocessing
   - Interactive visualizations
   - Data analysis and insights

## 🔍 Data Exploration Highlights

The analysis covers:
- Loading and examining the Google Play Store apps dataset
- Handling duplicates and missing values
- Converting data types for analysis
- Creating interactive visualizations with Plotly
- Analyzing app categories, ratings, and sizes
- Deriving insights from the app market data

## 🤝 Contributing

Contributions are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>