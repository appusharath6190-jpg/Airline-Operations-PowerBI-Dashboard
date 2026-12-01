# Airline Operations & Revenue Dashboard

A 6-page Power BI report built on airline passenger, booking, route and aircraft data. It shows where revenue comes from and how well seats, aircraft and routes are being used.

By Sharath Arkasali (PGPM Analytics) | [LinkedIn](https://www.linkedin.com/in/sharath-arkasali) | [GitHub Profile](https://github.com/appusharath6190-jpg?tab=repositories) | [This Project Repository](https://github.com/appusharath6190-jpg/Airline-Operations-PowerBI-Dashboard)

You can download the report here: [Download the Power BI Dashboard (.pbix)](https://github.com/appusharath6190-jpg/Airline-Operations-PowerBI-Dashboard/blob/main/Airline_Operations_Dashboard.pbix)

## The problem

The data was spread across four separate tables (passengers, travel orders, routes and aircraft) and was messy to read. It was hard for stakeholders to answer simple questions like where the revenue comes from, which routes and aircraft earn the most per seat, and which customers matter most. Because of that, decisions on pricing, fleet and route planning, loyalty targeting and meals or seating were mostly guesswork.

## What I did

I connected the four tables into one data model, wrote DAX measures for the key numbers, and built a dashboard that is easy to read and easy to click through, so a non-technical person can find an answer in a few clicks.

The dashboard helps with:
- pricing by route category (domestic vs international)
- fleet and route planning
- loyalty tier targeting
- meal and seating planning

## The data

- Travel period: 1 to 21 February 2023
- 1,213 bookings from 996 passengers
- 18 routes (12 domestic, 6 international)
- 24 aircraft (18 fit for travel, 6 not fit)

## Dashboard pages

There is a navigation bar at the top of every page. In Power BI Desktop, hold Ctrl and click a button to switch pages.

**1. About**
Project overview, business context and the data model summary.

![About page](01-about.png)

**2. Executive Summary**
Four KPI cards (Total Revenue, Weekend Travel %, Avg Seats Occupied per Flight, Premium Tier Share %), a trend of seats occupied by date, and revenue per seat by departure hour. The KPI cards show percentages as decimals, so 0.28 means 27.6% and 0.57 means 56.8%.

![Executive Summary page](02-executive-summary.png)

**3. Revenue Trends & Customer Mix**
Revenue over time, passengers by membership tier, and average ticket price by route category. There is a membership tier slicer on the right. In this screenshot it is set to Gold to show how the whole page changes when you filter. Clear the slicer to see all tiers.

![Revenue Trends page](03-revenue-trends-customer-mix.png)

**4. Fleet & Route Efficiency**
Revenue per seat by aircraft age, seat share by aircraft company, average revenue per passenger by loyalty tenure, and revenue per seat by departure time band.

![Fleet and Route Efficiency page](04-fleet-route-efficiency.png)

**5. Passenger Behaviour**
Revenue by gender, average revenue per passenger, and meals by membership tier. In this screenshot the Seat Position slicer is set to Window to show the page updating, so the numbers are for window seats only.

![Passenger Behaviour page](05-passenger-behaviour.png)

**6. Route Deep Dive**
Revenue and ticket price by route and seat, passengers by membership tier, and passengers by sector.

![Route Deep Dive page](06-route-deep-dive.png)

## Key findings

- International tickets average 14,689 vs 8,903 for domestic, about 65% higher. International is only 32% of bookings but brings in 43.6% of revenue.
- The top 3 routes by revenue are all international: Delhi - Dubai (1.21M, 9.3%), Mumbai - Dubai (1.13M) and Mumbai - Colombo (1.05M). Together they make up 25.9% of revenue.
- Delhi - Mumbai is the busiest sector with 335 bookings (27.6%) and 22.8% of revenue.
- Revenue per seat changes a lot by departure time. The 11:00 flight earns 4,933 per seat and the 22:00 flight earns 1,689. Late night routes average 1,848 per seat vs 3,356 for evening routes.
- Older aircraft (10+ years, all Airbus A320) earn 3,208 per seat vs 2,923 for mid-life aircraft. Airbus has 63.6% of the fleet's seats and Boeing 36.4%.
- 6 of the 24 aircraft (25%) are marked not fit for travel.
- Monday has the most bookings (325, or 26.8%). The busiest day was 6 Feb with 153 bookings and 1.71M revenue (13.1% of the total). The quietest day was 16 Feb with 22 bookings.
- Revenue is fairly even across membership tiers. Platinum is highest at 2.64M (20.2%). Gold, Platinum and Titanium together are 56.8% of passengers, and 58 passengers have no membership.
- 826 of 996 passengers (83%) are long-term members, but new members (under 2 years) have the highest revenue per passenger at 13,452, vs 13,210 for veterans and 12,329 for loyal members.
- Vegan is the most chosen meal (315 bookings, 26%). Seat choice is close to even (Aisle 422, Window 399, Middle 392), and male and female passengers bring in almost the same revenue (50.2% vs 49.8%).

## Headline numbers

| Measure | Value |
|---|---|
| Total revenue | 13,072,422 |
| Average revenue per passenger | 13,125 |
| Average ticket price | 10,832 |
| Revenue per seat | 3,030 |
| Avg seats occupied per flight | 67.4 |
| Weekend travel | 27.6% |
| Premium tier share | 56.8% |
| Peak hour revenue (7, 8, 18, 19 hrs) | 18.4% |

Revenue is the ticket price of each booked route, added up across all bookings. The source data does not state a currency, so amounts are shown as plain numbers.

## Data model and DAX

Tables: Passengers, Travel Orders, Routes, Aircrafts, plus a separate Measure Table that holds all the DAX.

Relationships (many to one):
- Travel Orders[Route ID] to Routes[Route ID]
- Travel Orders[Pass_ID] to Passengers[Passenger ID]
- Routes[Aircraft ID] to Aircrafts[Aircraft Number]

Calculated columns: Seat Position Type, Loyalty Tenure, Aircraft Age Bucket, Route Duration Category and Departure Hour.

Measures (14): Total Revenue, Total Passengers, Average Ticket Price, Avg Revenue per Passenger, Revenue per Seat, Avg Seats Occupied per Flight, Weekend Travel %, Premium Tier Share %, Seats Share by Company %, Peak Hour Revenue %, High-Value Passenger %, Meal Preference Distribution %, Oldest Active Aircraft Age and Total no of meals.

## How to open the report

1. [Download the Power BI Dashboard (.pbix)](PASTE_GOOGLE_DRIVE_SHARE_LINK_HERE) from Google Drive.
2. Open it in Power BI Desktop (free, Windows only).
3. Use the buttons at the top to move between pages. Hold Ctrl and click in Power BI Desktop.

If you don't have Power BI Desktop, the screenshots above show every page.

## Tools

Power BI Desktop, DAX, data modelling, dashboard design.

## Repository structure

```
Airline-Operations-PowerBI-Dashboard/
├── README.md
├── Airline_Operations_Dashboard.pbix (downloaded from Google Drive)
├── 01-about.png
├── 02-executive-summary.png
├── 03-revenue-trends-customer-mix.png
├── 04-fleet-route-efficiency.png
├── 05-passenger-behaviour.png
└── 06-route-deep-dive.png
```
