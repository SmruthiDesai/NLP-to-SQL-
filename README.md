
# 🏭 NLP-SQL Translator:

**Convert Natural Language Questions to SQL Queries and Visualize Results**
Powered by **Llama3 + Ollama + MySQL**, this project allows business users to ask database questions in plain English and get precise SQL outputs along with interactive visualizations.

---

## 💡 Project Overview

This project enables users to:

* Translate **natural language questions** into SQL queries using **Llama3 (Ollama)**.
* Execute queries on a **MySQL database** containing customer, product, sales, and promotional data.
* View **tabular results** and **interactive charts** (Bar, Line, Pie) for quick insights.
* Use **voice input** for hands-free querying.
* Automatically format **percentages, rates, and aggregated metrics**.

> Example queries:
>
> * "Count customers by gender"
> * "List products with low stock"
> * "Average purchase value of customers aged 25-35"

---

## 🗂️ Database Schema

The system uses multiple tables to capture **customer behavior, product information, sales, and promotions**:

* `customer_info` – Age, gender, income, loyalty program, churn status
* `customer_behavior_metrics` – Purchases, frequency, transaction details
* `product_info` – Product details, category, rating, stock, return rates
* `transaction_data` – Transactions, payments, quantities, discounts
* `promotional_data` – Promotions, effectiveness, channels, discounts
* `sales_data` – Total sales, returns, discounts

*(Full schema with columns is available in `config.json` for LLM context.)*

---

## ⚙️ Features

1. **Natural Language → SQL Conversion**
   Uses Llama3 to convert user questions into precise SQL queries, following best practices for joins, aggregations, and calculations.

2. **Dynamic SQL Execution**
   Queries run on MySQL, returning raw data and formatted results.

3. **Visualization**

   * Bar, Line, and Pie charts for numeric data
   * Automatic chart generation for small datasets (≤20 rows)
   * Color-coded datasets for clarity

4. **Voice Input**
   Query your database using speech (Chrome supported).

5. **Responsive & User-Friendly UI**
   Built with **Bootstrap 5**, fully mobile-friendly, with copy-to-clipboard functionality for SQL queries.

---

## 🛠️ Technologies Used

* **Backend:** Python, Flask
* **Database:** MySQL
* **NLP / LLM:** Llama3 via Ollama
* **Frontend:** HTML, Bootstrap 5, Chart.js, JavaScript
* **Others:** Voice recognition (webkitSpeechRecognition), CSS animations

---

## 🚀 How to Run

1. **Clone the repository**

```bash
git clone https://github.com/your-username/nlp-sql-manufacturing.git
cd nlp-sql-manufacturing
```

2. **Install dependencies**

```bash
pip install flask mysql-connector-python ollama
```

3. **Setup configuration**

* Create `config.json` with your MySQL credentials:

```json
{
  "host": "localhost",
  "user": "your_user",
  "password": "your_password",
  "database": "manufacturing_db"
}
```

4. **Run the Flask app**

```bash
python app.py
```

5. **Open in browser**

```
http://127.0.0.1:5000/
```

---

## 📦 API Endpoint

* **POST `/api/query`**
  Accepts JSON payload with `question`:

```json
{
  "question": "List products with low stock"
}
```

* Returns SQL, query results, and optional chart data in JSON format.

---

## ⚡ Future Improvements

* Support **more complex analytics** (time-series, cohort analysis)
* Add **export to Excel / PDF** functionality
* Integrate **user authentication** for multi-user setups
* Enhance **error handling** and **query optimization**

---

