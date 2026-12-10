# Keggle---Instacart-Exploratory-Data-Analysis

# 🛒 Instacart Market Basket Analysis – EDA & Prediction

🔗 [Kaggle Competition Link](https://www.kaggle.com/c/instacart-market-basket-analysis)

## 📌 Objective
Instacart is a grocery ordering and delivery app. This project explores customers' past orders to understand **shopping behavior** and builds a model to **predict which previously purchased products a customer will reorder** in their next order.

## 📂 Dataset
- **Source:** Kaggle – Instacart Market Basket Analysis
- **Size:** 3 million+ orders from 200,000+ users
- **Files:**
  - `orders.csv` – order details (user, day of week, hour, days since prior order)
  - `order_products__prior.csv` / `order_products__train.csv` – products in each order
  - `products.csv`, `aisles.csv`, `departments.csv` – product information

## 🛠 Tools Used
Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn • Jupyter Notebook

## ⚙️ Project Workflow

### Part 1 – Data Exploration (`Data Exploration.ipynb`)
- Merged orders, products, aisles and departments into one view
- Cleaned and transformed the data for analysis
- Explored:
  - When customers shop (day of week and hour of day)
  - How often customers reorder (days since prior order)
  - Most popular products, aisles and departments
  - Reorder rates by product and department

### Part 2 – Prediction (`Predictions.ipynb`)
- Created user, product and user-product features (e.g. order count, reorder ratio)
- Trained a model to predict whether a product will be **reordered**
- Evaluated predictions with the F1 score

## 📊 Key Insights
- Most orders happen on **weekends** (Saturday & Sunday) and between **10 AM – 4 PM**
- Customers usually reorder **weekly (7 days)** or **monthly (30 days)**
- **Fresh fruits and vegetables** are the most ordered aisles, and **bananas** are the top product
- **Produce and dairy** have the highest reorder rates
- About **59% of products** in orders are reorders, so customers are very loyal to their usual items

## 📁 Files
| File | Purpose |
|------|---------|
| `Data Exploration.ipynb` | Data cleaning, transformation & EDA |
| `Predictions.ipynb` | Feature engineering & reorder prediction model |

## 🚀 Next Steps
- Try LightGBM / XGBoost for better accuracy
- Use association rules (Apriori) to find products often bought together
