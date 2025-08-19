# 📊 Zepto Sales Analysis (One-Day Data)

## 📌 Project Overview
The goal of this project is to simulate how a data analyst in e-commerce/retail would use SQL to:

✅ Set up and clean a messy real-world sales dataset

✅ Perform Exploratory Data Analysis (EDA) to explore categories, product availability, discounts, and pricing inconsistencies

✅ Implement Data Cleaning (handle nulls, drop invalid rows, convert grams → KG, paise → rupees, etc.)

✅ Write business-driven SQL queries to uncover insights into pricing, inventory, stock availability, revenue, and category performance

## 📁 Dataset Overview
The dataset was sourced from Kaggle (Zepto product listings) and mimics real-world e-commerce inventory data.

Each row represents a unique SKU (Stock Keeping Unit) with attributes like category, name, pricing, stock, and quantity. Duplicate product names exist since the same item may appear in different package sizes/weights/discounts.

### 🧾 Columns:

- **category** → Product category (e.g., Fruits, Packaged Food, Beverages)
- **name** → Product name as displayed on app
- **mrp** → Maximum Retail Price (originally in paise, converted to ₹)
- **discountPercent** → Discount applied on MRP
- **discountedSellingPrice** → Selling price after discount (converted to ₹)
- **availableQuantity** → Units available in stock
- **weightInGms** → Product weight (converted later to KG)
- **outOfStock** → Availability flag
- **quantity** → Number of units per package

## 🔧 Project Workflow

### 1️⃣ Database & Table Creation
```sql
create database SQLPROJECT2;
use SQLPROJECT2;

create table zeptodata(
	category varchar(25),
    name varchar(100),
    mrp float,
    discountPercent float,
    availableQuantity int,
    discountedSellingPrice float,
    weightInGms int,
    outOfStock varchar(10),
    quantity int
);
```

### 2️⃣ Data Import

- Imported CSV from Excel into MySQL.
- Fixed encoding issues and removed auto-added columns (MyUnknownColumn_[0]).

### 3️⃣ 🔍 Data Exploration

- Counted rows & distinct categories/products
- Checked for null values
- Verified stock vs out-of-stock items

### 4️⃣ 🧹 Data Cleaning

- Dropped unknown/invalid columns
- Deleted rows with zero quantity or mrp
- Converted grams → KG and paise → rupees
- Replaced outOfStock with a clean boolean flag (isStockExist)

### 5️⃣ 📊 Business Analysis Queries

- **Q1**: Top 10 best-value products (by discount %)
- **Q2**: High MRP products that are out of stock
- **Q3**: Estimated revenue by category
- **Q4**: Premium products (MRP > ₹500, low discount)
- **Q5**: Top 5 categories by average discount
- **Q6**: Price-per-gram analysis for value products
- **Q7**: Grouped products into Low, Medium, Bulk weight categories
- **Q8**: Total inventory weight per category

### 6️⃣ 🔎 Findings

- Top Performing Categories → Packaged Food, Ice Cream & Desserts, Chocolates & Candies

- Least Performing Categories → Fruits & Vegetables, Health & Hygiene, Biscuits

- Top Performing Products → Ghee, Pet Food, Premium Cereals

- Least Performing Products → Banana Leaf, Scrubber, Cabbage

- Stock Insights → High availability in Cooking Essentials, Munchies, Packaged Food.

- Out-of-Stock Bestsellers → Kellogg’s Corn Flakes, MTR Vermicelli, Pedigree Puppy Food.

### 7️⃣ 🛠️ Stored Procedure

A stored procedure SalesAmount was created to fetch sales amount for a given product name:
```sql
delimiter $$
create procedure SalesAmount(in productName varchar(50))
begin
    if exists (select 1 from zeptodata where name=productName)
    then
		select sum(dspInRuppes) as totalSalesAmount
		from zeptodata
		where name=productName;
    else
		select "No such product name is present in dataset" as message;
	end if;
end $$
delimiter ;

call SalesAmount('onion');
```

## 📈 Insights & Conclusions

**Business Strengths**: Packaged Food, Ice Cream & Chocolates generate the most revenue.

**Weak Areas**: Fruits & Vegetables + Health & Hygiene categories contribute the least.

**Product Strategy**: Premium items (A2 Ghee, Pet Food, Muesli) are strong revenue drivers → should be promoted more.

**Inventory Strategy**: Some bestsellers go out of stock — better stock planning can avoid lost sales.

**Pricing Strategy**: High MRP products with low discounts may restrict sales → discount optimization needed.

## 📌 Conclusion:
This one-day Zepto dataset reflects real-world retail challenges like stockouts, pricing inefficiencies, and uneven category performance.
The analysis highlights which categories to expand, which products to promote, and where stock/discount strategies can be improved.

## 🚀 How to Run
Clone the repo and import the dataset into MySQL:

git clone https://github.com/yourusername/zeptosales-sql-analysis.git

cd zeptosales-sql-analysis

Run the SQL script (**project2_code.sql**) to create table & load data.
Execute the cleaning + analysis queries.

**Use:**
```SQL
CALL SalesAmount('onion');
```
to test the stored procedure.

## 🔮 Future Enhancements

- Automate cleaning via stored procedures & triggers

- Build dashboards in Power BI/Tableau

- Extend to multi-day data for time-series analysis

# 👨‍💻 Author: DASAPPAGARI SAI KIRAN REDDY

**💼 LinkedIn:** [https://www.linkedin.com/in/dasappagari-sai-kiran-reddy/]

**📊 GitHub:** [https://github.com/DSAIKIRANREDDY]
