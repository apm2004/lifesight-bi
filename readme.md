# Marketing Intelligence Dashboard

This repository contains the source data and documentation for a business intelligence dashboard built to analyze marketing performance across multiple channels.

## 🚀 Live Dashboard

The interactive dashboard is hosted on Google Looker Studio.

**[➡️ View the Live Dashboard Here]([https://lookerstudio.google.com/reporting/1d932271-fbbf-4d6a-9ee6-3090088a04f5])**

---
## 📊 Dashboard Preview

![Dashboard Preview](/assets/Screenshot 2025-09-15 063452.png)

---
## 🎯 Project Objective

The goal of this project was to create a comprehensive and interactive dashboard for marketing leadership. It is designed to provide clear insights into key business questions regarding overall performance, trends, and channel efficiency.

---
## 🗂️ Data Sources and Preparation

The dashboard is powered by four source files, which can be found in the `/data` folder:

* `Google.csv`: Performance data for the Google channel.
* `Facebook.csv`: Performance data for the Facebook channel.
* `TikTok.csv`: Performance data for the TikTok channel.
* `business.csv`: Top-level business outcomes (Conversions, Revenue).

**Data Preparation Steps:**
The individual channel files were combined and then joined with the business data in Google Sheets to create a single, unified data source. Key calculated fields like **ROAS (Return On Ad Spend)** were created during this process.

---
## 🛠️ Tools Used

* **Data Storage & Preparation**: Google Sheets
* **BI & Visualization**: Google Looker Studio