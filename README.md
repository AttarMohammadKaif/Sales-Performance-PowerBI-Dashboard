# Sales & Supply Chain Performance Analysis Dashboard (Power BI)

## Project Overview
An interactive, 6-page Power BI report analyzing sales revenue, profit margins, supplier lead times, inventory stock levels, and global shipment performance to identify growth opportunities and operational bottlenecks.

📄 **[Download Full PDF Report](Overview.pdf)** | 📊 **[Download Power BI File (.pbix)](Sales_Performance_Dashboard.pbix)**

## Key Business Insights
* **Top Revenue Driver:** Generated **186.86M Gross Revenue**, **176.95M Total Revenue**, and **48.56M Profit** across 187K orders. **Online** (73.24M revenue / 20.15M profit) and **Retailer** (71.51M revenue / 19.56M profit) channels drove over 80% of total sales, led by **Amazon.com Inc.** (37M) and **Flipkart** (36M).
* **Operational & Margin Bottleneck:** Out of 7,500 tracked shipments, **573 were delayed**, with **Maersk Line** accounting for the highest delay count (87) primarily due to **Carrier Capacity** and **Documentation Issues**. Meanwhile, **Galaxy S24 Ultra** (25K stock) and **Galaxy Buds2 Pro** (22K stock) recorded the highest defect volumes.
* **Seasonal Trend & Supplier Efficiency:** Sales revenue and inventory stock peaked sharply in **October and December**, while shipment costs climbed past **2.0M in December**. On the sourcing side, **Samsung Vietnam** (9.39 days) and **Samsung India** (9.46 days) delivered the fastest average lead times, whereas **Taiwan Semiconductor Mfg** achieved the highest quality score (**98.1**).

## Dashboard Previews

### Home
![Home](Overview.jpeg)

### 1. Executive Overview
![Executive Overview](executive_overview.jpeg)

### 2. Supplier Performance
![Supplier Performance](supplier_analysis.jpeg)

### 3. Inventory & Production
![Inventory & Production](inventory_production.jpeg)

### 4. Shipment & Logistics
![Shipment & Logistics](shipment_logistics.jpeg)

### 5. Customer & Channel Revenue
![Customer & Channel Revenue](customer_revenue.jpeg)

## Tools & Techniques Used
* **Power BI Desktop:** Multi-page report architecture, custom navigation buttons, KPI cards, combo charts, donut charts, and geospatial Bing maps.
* **Power Query:** Data cleaning, null handling, standardization, and table transformations across sales, inventory, and logistics datasets.
* **DAX:** Custom measures for Gross/Net Revenue, Profit Margin, YoY Revenue Growth, Average Lead Time, Quality Score, and Inventory Reorder Points.
