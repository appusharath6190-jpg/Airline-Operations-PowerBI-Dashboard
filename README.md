<a id="top"></a>

<div align="center">

# ✈️ Airline Operations & Revenue Dashboard

### From messy airline data to clear, confident decisions, in one Power BI report

<img src="https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
<img src="https://img.shields.io/badge/DAX-14_Measures-1F6FEB?style=for-the-badge" alt="DAX">
<img src="https://img.shields.io/badge/Report_Pages-6-2EA043?style=for-the-badge" alt="6 pages">
<img src="https://img.shields.io/badge/Bookings_Analysed-1,213-E8590C?style=for-the-badge" alt="Bookings">

<br><br>

[![Download .pbix](https://img.shields.io/badge/⬇_Download-.pbix_File-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](PowerBI/Airline_Operations_Dashboard.pbix)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sharath_Arkasali-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sharath-arkasali)
[![GitHub](https://img.shields.io/badge/GitHub-More_Projects-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/appusharath6190-jpg?tab=repositories)

<br>

**Jump to:**

[![Problem](https://img.shields.io/badge/🎯_Business_Problem-34495E?style=flat-square)](#problem)
[![KPIs](https://img.shields.io/badge/📊_Headline_KPIs-34495E?style=flat-square)](#kpis)
[![Insights](https://img.shields.io/badge/💡_Key_Insights-34495E?style=flat-square)](#insights)
[![Pages](https://img.shields.io/badge/🖼️_Dashboard_Pages-34495E?style=flat-square)](#pages)
[![Model](https://img.shields.io/badge/🧩_Data_Model-34495E?style=flat-square)](#model)
[![DAX](https://img.shields.io/badge/🧮_DAX_Measures-34495E?style=flat-square)](#dax)
[![Open](https://img.shields.io/badge/🚀_How_to_Open-34495E?style=flat-square)](#open)

</div>

---

<a id="problem"></a>
## 🎯 Business Problem

Airline data sits across four separate tables (passengers, travel orders, routes, aircraft). In raw form it was **messy and hard to read**, so stakeholders could not quickly answer basic questions:

- Where does revenue come from?
- Which routes and aircraft earn the most per seat?
- Which customers matter most?

Without one clear view, decisions on pricing, fleet and route planning, loyalty targeting and meal/seating planning relied on guesswork.

### ✅ What this dashboard does

I modelled the data into a clean structure, built reusable DAX measures, and presented everything in a **visually simple, attractive dashboard** that a non-technical stakeholder can use in a few clicks.

| Decision area | Supported by |
|---|---|
| 💰 Pricing by route category (domestic vs international) | Revenue Trends & Customer Mix |
| 🛩️ Fleet and route planning | Fleet & Route Efficiency, Route Deep Dive |
| 🏅 Loyalty-tier targeting | Revenue Trends, Passenger Behaviour |
| 🍽️ Meal and seating planning | Passenger Behaviour |

### 🗂️ Dataset at a glance

| Travel period | Bookings | Unique passengers | Routes | Aircraft |
|:---:|:---:|:---:|:---:|:---:|
| **1 to 21 Feb 2023** | **1,213** | **996** | **18** (12 domestic, 6 international) | **24** (18 fit, 6 not fit) |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

<a id="kpis"></a>
## 📊 Headline KPIs

| 💰 Total Revenue | 👤 Revenue per Passenger | 🎟️ Avg Ticket Price | 💺 Revenue per Seat |
|:---:|:---:|:---:|:---:|
| **13,072,422** | **13,125** | **10,832** | **3,030** |

| ✈️ Avg Seats Occupied / Flight | 📅 Weekend Travel | 🏅 Premium Tier Share | ⏰ Peak Hour Revenue |
|:---:|:---:|:---:|:---:|
| **67.4** | **27.6%** | **56.8%** | **18.4%** |

| ⭐ High-Value Passengers | 🌱 Vegan Meal Share | 🛠️ Oldest Active Aircraft |
|:---:|:---:|:---:|
| **47.3%** | **26.0%** | **12 years** |

<sub>Revenue is the ticket price of each booked route, summed across all bookings. Amounts are in the currency units of the source data.</sub>

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

<a id="insights"></a>
## 💡 Key Insights

| | Insight | The numbers |
|:---:|---|---|
| 🌍 | **International routes earn more per ticket but carry fewer bookings.** | Avg ticket 14,689 vs 8,903 domestic (about 65% higher). Only 6 of 18 routes and 32% of bookings, yet 43.6% of revenue (5.70M of 13.07M). |
| 🏆 | **The top 3 routes are all international.** | Delhi - Dubai 1.21M (9.3%), Mumbai - Dubai 1.13M, Mumbai - Colombo 1.05M. Together 25.9% of total revenue. |
| 🚦 | **Delhi - Mumbai is the busiest sector.** | 335 bookings (27.6% of all bookings), 22.8% of revenue, across 5 flights. |
| 🕒 | **Revenue per seat varies a lot by departure time.** | 11:00 departure earns 4,933 per seat; 22:00 earns only 1,689. Late Night routes 1,848 vs Evening 3,356, the weakest slot. |
| 🛩️ | **Older aircraft earn slightly more per seat.** | "Old" (10+ yrs, all Airbus A320) 3,208 vs "Mid-life" 2,923, about 10% higher. Airbus holds 63.6% of fleet seats, Boeing 36.4%. |
| 🛠️ | **A quarter of the fleet is unavailable.** | 6 of 24 aircraft (25%) are marked not fit for travel. |
| 📅 | **Demand peaks on Mondays and weekends.** | Monday has 325 bookings (26.8%); Saturday 171, Sunday 164. Busiest day, 6 Feb 2023: 153 bookings and 1.71M revenue (13.1% of total) vs 22 bookings on the quietest day, 16 Feb. |
| 🏅 | **Revenue is spread evenly across membership tiers.** | Platinum 2.64M (20.2%), Gold 2.51M, Silver 2.46M, Base 2.40M, Titanium 2.29M. Premium tiers are 56.8% of passengers; 58 passengers have no membership. |
| 🔁 | **Most customers are long-standing members, but newer ones spend more.** | 826 of 996 passengers (83%) are Veteran, yet New members (under 2 yrs) have the highest revenue per passenger: 13,452 vs 13,210 Veteran and 12,329 Loyal. |
| ⚖️ | **Preferences are balanced.** | Vegan is the top meal (315 bookings, 26.0%), Vegetarian the lowest (278). Seats: Aisle 422, Window 399, Middle 392. Male 50.2% vs Female 49.8% of revenue. |

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

<a id="pages"></a>
## 🖼️ Dashboard Pages

| # | Page | Question it answers |
|:---:|---|---|
| 1 | **About** | What is this report and how do I navigate it? |
| 2 | **Executive Summary** | How is the airline performing overall? |
| 3 | **Revenue Trends & Customer Mix** | Which tiers and route categories drive revenue over time? |
| 4 | **Fleet & Route Efficiency** | Which aircraft and routes earn the most per seat? |
| 5 | **Passenger Behaviour** | How do gender, meals and seating relate to revenue? |
| 6 | **Route Deep Dive** | Which routes, seats and sectors contribute most? |

### 1️⃣ About
Project overview, business context, data model summary and navigation buttons.

<img src="Screenshots/01-about.png" alt="About page" width="100%">

### 2️⃣ Executive Summary
KPI cards (Total Revenue, Weekend Travel %, Avg Seats Occupied per Flight, Premium Tier Share %), seat occupancy trend by date and revenue per seat by departure hour.

<img src="Screenshots/02-executive-summary.png" alt="Executive Summary page" width="100%">

### 3️⃣ Revenue Trends & Customer Mix
Revenue over time (year > quarter > month > day drill-down), passengers by membership tier, average ticket price by route category, with membership tier and meal slicers.

<img src="Screenshots/03-revenue-trends-customer-mix.png" alt="Revenue Trends and Customer Mix page" width="100%">

<sub>💡 The Membership Tier slicer is set to **Gold** in this screenshot to show how every chart on the page updates when you filter. Clear the slicer to see all tiers.</sub>

### 4️⃣ Fleet & Route Efficiency
Revenue per seat by aircraft age bucket, seat share by aircraft company, average revenue per passenger by loyalty tenure, and revenue per seat by departure time band.

<img src="Screenshots/04-fleet-route-efficiency.png" alt="Fleet and Route Efficiency page" width="100%">

### 5️⃣ Passenger Behaviour
Revenue by gender, average revenue per passenger, meal counts by membership tier, with a seat position slicer.

<img src="Screenshots/05-passenger-behaviour.png" alt="Passenger Behaviour page" width="100%">

### 6️⃣ Route Deep Dive
Route-level revenue and ticket price table with seat details, passengers by membership tier and passengers by sector.

<img src="Screenshots/06-route-deep-dive.png" alt="Route Deep Dive page" width="100%">

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

<a id="model"></a>
## 🧩 Data Model

**Tables:** Passengers (996 rows) · Travel Orders (1,213) · Routes (18) · Aircrafts (24) · Measure Table (all DAX)

**Relationships (many-to-one)**
- Travel Orders `Route ID` ➜ Routes `Route ID`
- Travel Orders `Pass_ID` ➜ Passengers `Passenger ID`
- Routes `Aircraft ID` ➜ Aircrafts `Aircraft Number` (both-direction filtering)

<details>
<summary><b>🔧 Calculated columns (click to expand)</b></summary>

<br>

| Column | Logic |
|---|---|
| Seat Position Type | Seat letter A/F = Window, C/D = Aisle, otherwise Middle |
| Loyalty Tenure | Membership age under 2 yrs = New, under 5 = Loyal, otherwise Veteran |
| Aircraft Age Bucket | Under 5 yrs = New, under 10 = Mid-life, otherwise Old |
| Route Duration Category | Departure hour: before 8 = Early Morning, before 12 = Morning, before 17 = Afternoon, before 21 = Evening, otherwise Late Night |
| Departure Hour | Hour extracted from Departure Time |

</details>

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

<a id="dax"></a>
## 🧮 DAX Measures

<details>
<summary><b>📐 All 14 measures with logic and results (click to expand)</b></summary>

<br>

| Measure | Logic | Result |
|---|---|---|
| Total Revenue | Sum of the related route ticket price for every booking | 13,072,422 |
| Total Passengers | Distinct count of Passenger ID | 996 |
| Average Ticket Price | Average of route ticket price | 10,832 |
| Avg Revenue per Passenger | Total Revenue / distinct passengers | 13,125 |
| Revenue per Seat | Total Revenue / seats of the aircraft assigned to routes | 3,030 |
| Avg Seats Occupied per Flight | Bookings / distinct routes | 67.4 |
| Weekend Travel % | Saturday and Sunday bookings / all bookings | 27.6% |
| Premium Tier Share % | Gold, Platinum and Titanium passengers / all passengers | 56.8% |
| Seats Share by Company % | Company seats / total fleet seats | Airbus 63.6%, Boeing 36.4% |
| Peak Hour Revenue % | Revenue from 7, 8, 18, 19 hr departures / total revenue | 18.4% |
| High-Value Passenger % | Passengers with above-average membership points / all passengers | 47.3% |
| Meal Preference Distribution % | Vegan bookings / all bookings | 26.0% |
| Oldest Active Aircraft Age | Max age (years) of aircraft fit for travel | 12 |
| Total no of meals | Count of bookings | 1,213 |

</details>

<div align="right"><a href="#top">⬆ Back to top</a></div>

---

<a id="open"></a>
## 🚀 How to Open the Report

1. Click the **⬇ Download .pbix File** button at the top (or open the `PowerBI` folder)
2. Open the file in **Power BI Desktop** (free, Windows only)
3. Use the navigation buttons in the top bar to move between pages (hold **Ctrl** and click in Power BI Desktop; a plain click works once published online)

No Power BI Desktop? Browse the screenshots in [Dashboard Pages](#pages).

## 🛠️ Tools Used

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-1F6FEB?style=flat-square)
![Data Modelling](https://img.shields.io/badge/Data_Modelling-2EA043?style=flat-square)
![Dashboard Design](https://img.shields.io/badge/Dashboard_Design-E8590C?style=flat-square)

## 📁 Repository Structure

```
Airline-Operations-PowerBI-Dashboard/
│
├── README.md
│
├── PowerBI/
│   └── Airline_Operations_Dashboard.pbix
│
└── Screenshots/
    └── 01-about.png ... 06-route-deep-dive.png
```

---

<div align="center">

### 👋 Let's connect

**Sharath Arkasali** | PGPM (Analytics)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sharath-arkasali)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/appusharath6190-jpg?tab=repositories)

<a href="#top">⬆ Back to top</a>

</div>
