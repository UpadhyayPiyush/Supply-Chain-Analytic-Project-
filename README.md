# Supply Chain Analytics: Sales, Inventory & Shipment Optimization

## Project Overview
This project focuses on end-to-end Supply Chain Analytics using a real-world dataset to analyze sales performance, inventory efficiency, and shipment operations. The objective of the analysis is to identify operational inefficiencies within the supply chain and provide data-driven insights to improve business performance.

The analysis covers the complete lifecycle of supply chain operations — from data preprocessing and exploratory analysis in Python to interactive business intelligence reporting in Power BI. Key operational metrics such as Net Sales, Profit Margin, Order Volume, Warehouse Inventory, Storage Cost, Shipping Time, and Late Shipment Rate were analyzed to evaluate the overall efficiency of the company’s supply chain.

The final output is a multi-page Power BI dashboard designed for different business stakeholders including Sales Managers, Inventory Managers, and Shipping Managers, enabling them to monitor operational performance and identify areas of improvement.

---

## Business Problem & Objective
Modern supply chains involve complex coordination between suppliers, warehouses, logistics partners, and customers. Inefficiencies in inventory management, shipment delays, or supply disruptions can significantly impact business performance and customer satisfaction.

The objective of this project is to:

- Analyze overall business performance through metrics such as net sales, profit, orders, and customer demand.
- Evaluate inventory management efficiency through warehouse inventory levels, storage cost, and fulfillment times.
- Identify shipment inefficiencies such as shipping delays, delivery performance, and late shipment rates.
- Investigate supply chain disruptions and understand their impact on revenue and product availability.
- Enable data-driven decision making through interactive dashboards for business monitoring and operational improvement.

This project simulates how organizations can use analytics to diagnose supply chain problems and implement strategies to improve operational efficiency.

---

## Dataset Description
The dataset consists of three primary tables representing different components of the supply chain:

### Order and Shipment
This table contains customer order and shipping related information including:

- Customer identifiers and location
- Order date and shipment date
- Shipment mode
- Gross sales and discounts
- Order quantity

### Inventory
This table represents warehouse inventory information including:

- Product name, category, and department
- Warehouse inventory levels
- Inventory cost per unit
- Storage cost
- Monthly inventory records

### Fulfillment
This table provides supplier and fulfillment related information including:

- Product name
- Warehouse order fulfillment time

Together, these tables allow analysis of customer demand, inventory availability, and shipment operations.

---

## Tools & Technologies
- **Python**: Used for data preprocessing, data cleaning, exploratory data analysis (EDA), and inventory segmentation analysis.
- **Power BI**: Used for data modeling, KPI tracking, and building interactive dashboards to monitor supply chain performance.
- **ABC-XYZ Inventory Segmentation**: Applied to classify products based on revenue contribution and demand volatility.
- **Exploratory Data Analysis (EDA)**: Used to analyze patterns, trends, and operational inefficiencies in the supply chain dataset.
- **GitHub**: Used for documentation and version control of the analytics workflow.

---

## Project Workflow
- **Data Preparation & Cleaning**: Raw data was cleaned by removing unnecessary columns, fixing data types, handling missing values, and correcting inconsistencies in product naming between tables.
- **Feature Engineering**: Several business metrics were created such as Shipping Time, Delay Shipment classification, Net Sales, Unit Price, Profit Margin, and Storage Cost.
- **Exploratory Data Analysis**: EDA was conducted to analyze trends in sales, customer demand, inventory levels, and shipment performance.
- **Inventory Segmentation**: ABC-XYZ segmentation was applied to classify products based on revenue contribution and demand volatility.
- **Dashboard Development**: Power BI dashboards were built to visualize key operational metrics across business performance, inventory management, and shipment operations.

---

## Data Preprocessing & Feature Engineering
Several preprocessing steps were performed to improve data quality:

- Removed unnecessary columns such as **Order Item ID** and **Order Time**
- Fixed incorrect **data types**
- Cleaned **customer country values**
- Checked for **missing values and duplicates**
- Identified **product name inconsistencies between order and inventory tables**
- Removed invalid shipping time values where **Shipping Time < 0 or > 28 days**

### New Features Created
- **Shipping Time** = Shipment Date – Order Date
- **Delay Shipment** classification (Late / On Time)
- **Late Shipment Rate** = Late Orders / Total Orders
- **Net Sales** = Gross Sales – Discount
- **Unit Price** = Gross Sales / Order Quantity
- **Profit Margin** = Total Profit / Net Sales
- **Storage Cost** = Inventory Cost per Unit × Warehouse Inventory

These features enabled deeper analysis of operational performance.

---

## Inventory Segmentation (ABC-XYZ Method)

Inventory segmentation was applied to categorize products based on **value contribution** and **demand volatility**.

### ABC Segmentation (Revenue Contribution)
- **A Products**: Top 80% revenue generating products
- **B Products**: Next 15% revenue contribution
- **C Products**: Remaining 5% low value products

### XYZ Segmentation (Demand Variability)
- **X**: Stable demand (Coefficient of Variation < 0.25)
- **Y**: Moderate variability (0.25 – 0.5)
- **Z**: Highly irregular demand (> 0.5)

This segmentation helped identify high-value products with stable demand and low-value products contributing little revenue.

---

## Key Insights
- The company generated approximately **$5.5M in net sales with a high profit margin of ~72%**, indicating strong operational profitability during stable periods.
- A sharp **decline in revenue and order volume occurred in Q4 2017**, primarily caused by the disappearance of major revenue-driving product departments such as Apparel, Fan Shop, Footwear, and Golf.
- The supply chain frequently experienced **inventory overstock situations where inventory levels exceeded demand by up to ~30%**, resulting in unnecessary storage costs.
- Shipment operations showed a **high late shipment rate averaging around 40%**, indicating inefficiencies in the delivery and logistics system.
- Late shipments occurred consistently across regions, suggesting that the issue was likely related to the company’s delivery process rather than supplier fulfillment time.

---

## Recommendations
- **Restore key revenue-driving product segments** by identifying alternative suppliers and diversifying the supplier network to avoid future supply disruptions.
- **Improve inventory management** through demand forecasting, safety stock planning, and well-defined reorder points to reduce overstock situations.
- **Optimize delivery operations** by redesigning transportation routes and improving logistics partnerships to reduce late shipment rates.
- **Expand logistics infrastructure** by establishing regional warehouses in strategic locations such as Asia to improve global distribution efficiency.
- **Monitor demand trends continuously** to align inventory supply with customer demand patterns and avoid supply-demand mismatches.

---

## Report View
### Business Performance Dashboard
![Business Performance](https://github.com/UpadhyayPiyush/Supply-Chain-Analytic-Project-/blob/main/Visuals/Img2.png)

### Inventory Management Dashboard
![Inventory Management](https://github.com/UpadhyayPiyush/Supply-Chain-Analytic-Project-/blob/main/Visuals/Img3.png)

### Shipment Management Dashboard
![Shipment Management](https://github.com/UpadhyayPiyush/Supply-Chain-Analytic-Project-/blob/main/Visuals/Img4.png)

---

## Conclusion
This project demonstrates how supply chain data can be transformed into actionable business insights through structured data analysis and interactive business intelligence reporting. By analyzing sales trends, inventory efficiency, and shipment performance, the project identifies critical operational challenges affecting the company's supply chain.

The analysis reveals that supply chain disruptions, excessive inventory levels, and shipment inefficiencies were major factors affecting business performance. Through the use of Python for data analysis and Power BI for dashboard visualization, the project provides stakeholders with clear insights and practical recommendations to improve supply chain operations.

Overall, this project highlights the importance of data-driven decision making in supply chain management and demonstrates how analytics can help organizations optimize inventory, improve logistics performance, and maintain stable business growth.
