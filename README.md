# 🚖 Uber Supply–Demand Analysis

This project analyzes Uber ride request data to uncover supply-demand gaps and operational bottlenecks such as ride cancellations, unavailable cars, and peak-hour service shortages.  
It combines **SQL**, **Python (Jupyter)**, and **Power BI** for a complete data analytics workflow.

---

## 📂 Project Components

| File | Description |
|------|--------------|
| **Uber_data.ipynb** | Jupyter Notebook containing data cleaning, transformation, and exploratory data analysis (EDA) using Python (pandas, matplotlib, seaborn). |
| **uber_uber_table.sql** | MySQL schema defining the `uber_table` used for data import and SQL analysis. |
| **Uber Cleaned Modified - Dashboard.pdf** | Power BI dashboard visualizing key insights on Uber demand-supply trends. |

---

## 🧠 Project Overview

### 🎯 Objective
To analyze Uber ride request data and identify:
- When and where demand exceeds supply.
- Factors leading to cancellations and “No Cars Available”.
- Peak hours and high-demand locations.

### 📊 Key Insights (from Dashboard)
- **Peak Hours:** 5–9 AM and 5–9 PM show the highest ride requests.
- **Unavailability:** “No Cars Available” spikes during evening rush hours.
- **Pickup Points:** More trips originate from **the City** than the Airport, but the Airport faces higher no-car rates.
- **Completion Rate:** Only 42% of total requests result in completed trips.

---

## ⚙️ Technologies Used

- **Python Libraries:** pandas, matplotlib, seaborn, numpy
- **Database:** MySQL 8.0
- **Visualization:** Power BI
- **Tools:** Jupyter Notebook, MySQL Workbench, Power BI Desktop

---

## 🧩 Database Schema

```sql
CREATE TABLE uber_table (
  Request_id INT PRIMARY KEY,
  Pickup_point VARCHAR(50),
  Driver_id INT,
  Status VARCHAR(50),
  Request_timestamp DATETIME
);
```

---

## 🚀 How to Run the Project

### 1️⃣ Setup Database
1. Open MySQL Workbench.
2. Run the script:  
   ```bash
   SOURCE uber_uber_table.sql;
   ```
3. Import your cleaned CSV data into `uber_table`.

### 2️⃣ Run the Jupyter Notebook
1. Open `Uber_data.ipynb` in Jupyter Notebook or VS Code.
2. Execute cells sequentially to reproduce data cleaning and visualizations.

### 3️⃣ View Dashboard
1. Open `Uber Cleaned Modified - Dashboard.pdf` for Power BI dashboard screenshots.
2. (Optional) Recreate dashboard in Power BI using the same dataset.

---

## 📈 Future Improvements
- Add driver and customer profiles for deeper behavioral analysis.
- Automate Power BI refresh via SQL connection.
- Integrate machine learning to forecast demand.

---

## 👨‍💻 Author
**Debashish**  
🔗 [GitHub Profile](https://github.com/debashish967)  
📦 [Uber Repository](https://github.com/debashish967/Uber)

---

## 🏁 License
This project is licensed under the [MIT License](LICENSE).
