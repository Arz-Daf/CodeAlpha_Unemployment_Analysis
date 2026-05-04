# Unemployment Analysis with Python 📉

![Unemployment Analysis Banner](https://images.unsplash.com/photo-1591696205602-2f950c417cb9?ixlib=rb-4.0.3&auto=format&fit=crop&w=1000&q=80)

This repository contains my second task for the **CodeAlpha Data Science Internship**: Unemployment Analysis with Python.

## 📌 Project Overview
Unemployment is a critical economic indicator. The objective of this project is to analyze the unemployment rate in India, with a specific focus on the drastic impacts of the Covid-19 pandemic. By leveraging Python's data analysis libraries, this project uncovers trends, geographic disparities, and provides data-driven policy recommendations.

## 💾 Dataset
The dataset used in this project is from Kaggle:
**[Unemployment in India](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)**

*Note: To run the notebook locally, please download the CSV file from Kaggle and place it in this repository's root directory.*

## 🛠️ Technologies Used
- **Python 3.x**
- **Pandas & NumPy** (Data Cleaning and Manipulation)
- **Matplotlib & Seaborn** (Data Visualization)

## 📊 Key Analytical Steps
1. **Data Cleaning**: Stripped trailing spaces from column names and string values, handled missing values, and converted date strings into `datetime` objects.
2. **Exploratory Data Analysis (EDA)**: 
   - Visualized the average unemployment rate by state using Bar Charts.
   - Analyzed the temporal trend of unemployment.
3. **Covid-19 Impact Assessment**: Plotted a time-series line chart with a marked vertical line at the onset of the March 2020 lockdown to visualize the immediate economic shock.
4. **Correlation Analysis**: Used a heatmap to find relationships between the Estimated Employed workforce, Labour Participation Rate, and the Unemployment Rate.

## 💡 Key Insights
- **The Covid Shock**: There was an unprecedented spike in the unemployment rate immediately following the nationwide lockdown in late March 2020.
- **Geographic Disparity**: Certain macro-regions and states were hit significantly harder than others, indicating a need for localized economic relief.
- **Labor Participation**: As unemployment spiked, the overall estimated employed numbers and labor participation rates plummeted concurrently.

## 🚀 How to Run
1. Clone this repository.
2. Download the dataset from the Kaggle link provided above and place it in the folder.
3. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
4. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Unemployment_Analysis.ipynb
   ```

---
**Author**: [Muhammad Alfarizi Ramadhiyansa]  
**Internship**: CodeAlpha - Data Science Intern

