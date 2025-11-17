# 🚇 Delhi Metro Data Cleaning & Exploratory Data Analysis (EDA)

This project focuses on cleaning, processing, and analyzing Delhi Metro trip-level data using Python.  
The goal is to clean inconsistent station names, map stations to their correct metro lines, analyze passenger trends, and generate high-quality visual insights.

---

## 📌 Project Objectives

- Clean and normalize metro station names  
- Map each station to its correct **Metro Line Color** (Yellow, Blue, Red, etc.)  
- Identify busiest stations, routes, and days  
- Analyze line-wise passenger load and fare patterns  
- Explore fare distribution, distance vs fare behavior, and fare-per-km  
- Visualize key travel trends using Matplotlib & Seaborn  

---

## 🧹 Data Cleaning Steps

- Removed leading/trailing/multiple spaces  
- Converted all station names to **Title Case**  
- Replaced invalid/unknown stations with nearest valid metro stations  
- Created mapping lists for:
  - Yellow Line  
  - Blue Line  
  - Red Line  
  - Green Line  
  - Magenta Line  
  - Pink Line  
  - Violet Line  
  - Airport Express Line  
- Assigned a **Line Color** to each trip  
- Converted `Date` column to proper datetime format  

---

## 📊 Visual Analysis Performed

### **Ridership Trends**
- Monthly total passengers  
- Weekday-wise passenger pattern  
- Top 10 busiest origin stations  
- Passenger distribution (histogram)  

### **Metro Line Analysis**
- Total passengers by each line  
- Average fare by line  
- Line-wise revenue (Passengers × Fare)  
- Top 3 busiest & bottom 3 least-used lines  

### **Fare Analysis**
- Fare distribution (boxplot)  
- Distance vs Fare (scatter plot)  
- Fare per KM (histogram)  
- Ticket Type Share (Pie chart)  

---

## 📁 Project Structure

