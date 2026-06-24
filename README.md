# ✈️ Boeing Airline Analytics Dashboard | Power BI

A 6-page Power BI analytics solution built on a real relational airline operations database — flights, bookings, ticketing, boarding passes, aircraft fleet, and airports — connected live via ODBC (SQLite), not a pre-cleaned flat file. The report covers operational performance, revenue, and passenger behavior, and is designed to read like a stakeholder-ready BI product rather than a set of practice charts.

---

## 📊 Project at a Glance

| Metric | Value |
|---|---|
| Report pages | 6 |
| Source tables | 9 |
| Data model relationships | 14 (incl. 3 inactive, activated via `USERELATIONSHIP`) |
| DAX measures | 35+ |
| Total rows modeled | ~2.29 million |
| Total ticket revenue analyzed | 20,766,980,900 |
| Flights | 33,121 |
| Bookings | 262,788 |
| Tickets issued | 366,733 |
| Ticket-flight records | 1,045,726 |
| Boarding passes | 579,686 |
| Seats configured | 1,339 |
| Airports covered | 104 (101 cities) |
| Aircraft types | 9 (incl. Boeing 777, 767, 737; Airbus A319/320/321; Sukhoi Superjet; Bombardier CRJ) |

**Flight status breakdown:** Arrived 16,707 · Scheduled 15,383 · On Time 518 · Cancelled 414 · Departed 58 · Delayed 41

---

## 🗂️ Data Model & Preparation

The source is a 9-table relational schema (flights, bookings, tickets, ticket_flights, boarding_passes, seats, aircrafts_data, airports_data, plus a custom date table), pulled in via ODBC from a SQLite database — meaning the model had to be built from a normalized, OLTP-style structure rather than an already-flattened export.

Key steps taken during data preparation and modeling:

- **Power Query cleanup**: The `aircrafts_data` table stored aircraft model and seat configuration as a single delimited text field. Used `Table.SplitColumn` (on `:` and `,`) to break this into clean, usable columns for aircraft model name and range.
- **Date handling**: Converted `scheduled_departure`, `scheduled_arrival`, and `book_date` from datetime to date types, and derived Month/Day Name columns to support time-based analysis.
- **Custom date table**: Built independently with `CALENDAR()` + `ADDCOLUMNS` (Year, Month Number, Month Name, Quarter, Week Number, Day Name) so time intelligence isn't tied to a single transaction table.
- **Relationship design**: Modeled 14 relationships across the schema — boarding passes → flights, ticket_flights → flights & tickets, tickets → bookings, seats/flights → aircraft, etc. — with `ticket_flights → flights` set to bi-directional filtering so passenger and revenue measures filter correctly from either fact table.
- **Role-playing dimensions**: 3 relationships (e.g., `airports_data → flights[arrival_airport]`) were deliberately left inactive and activated only inside specific measures using `USERELATIONSHIP()`. This let arrival-airport and scheduling analysis happen without disturbing the primary departure-based relationships used everywhere else in the model.

---

## 🧮 DAX Highlights

The model includes 35+ measures organized in a dedicated `Measure` table. A few that show the analytical depth of the build:

```dax
On-Time Performance % =
DIVIDE(
    CALCULATE(COUNTROWS(flights), flights[status] IN {"Arrived","On Time"}),
    [Total Flights], 0
)

Load Factor % = DIVIDE([Total Boarding Passes], [Total Seat avaialble], 0)

User relation revenue =
CALCULATE(
    [Total Revenue],
    USERELATIONSHIP(airports_data[airport_code], flights[arrival_airport])
)

Growth Revenue =
VAR Growth = [MOM Revenue growth]
VAR currentYear = SELECTEDVALUE(date_table[Month Name])
VAR previousyeartext = IF(HASONEVALUE(date_table[Date]), currentYear - 1, "PM")
RETURN
    IF(ISBLANK(Growth), BLANK(),
        FORMAT(Growth,"0.00%") & IF(Growth > 0, " ▲ ", " ▼ ") & " vs " & previousyeartext)
```

Other measure groups built into the model: revenue split by fare class (Business/Comfort/Economy), cancellation rate, distinct routes, revenue per route, average passengers per flight, and MoM growth tracking for Revenue, Passengers, and Flights.

---

## 📸 Dashboard Preview

> Add your own screenshots to an `/images` folder in this repo and update the paths below — GitHub will render them automatically.

### 1. Executive Summary
<img width="1551" height="870" alt="Boeing D1" src="https://github.com/user-attachments/assets/e34f7e75-e2bb-4e3d-a12f-b1ad0dd33d1a" />

A single-screen KPI command center — Total Revenue, Bookings, Flights, Passengers, Arrivals, and Cancellation Rate as card visuals, backed by a revenue trend line and an aircraft performance chart. Built for a stakeholder who wants the full picture in one glance.

### 2. Revenue Overview
<img width="1547" height="872" alt="Boeing D2" src="https://github.com/user-attachments/assets/cea0a67a-953f-4518-bc7f-6c371e60b298" />

Breaks revenue down by aircraft model, by city, by fare class, and by airport (funnel chart), answering "where is the money actually coming from?" Includes month-over-month revenue growth with dynamic ▲/▼ labeling.

### 3. Flights Analysis
<img width="1551" height="868" alt="Bpeing D3" src="https://github.com/user-attachments/assets/bbd9012c-05ed-4430-b594-28cbd2547db6" />

An operations-focused page built around gauge visuals — Scheduled, Arrived, and Cancelled flight counts plus On-Time Performance % — alongside route and aircraft-level flight volume charts and a flight-ratio trend line.

### 4. Passenger Analysis
<img width="1547" height="866" alt="Boeing D4" src="https://github.com/user-attachments/assets/89f9e0f5-dd86-43a1-bace-2c889def37de" />

Passenger volumes by city and aircraft, fare-class distribution, load factor %, and weekly passenger trends — used to spot demand patterns across the network.

---

## 📑 Report Pages

- **🏠 Home** — Branded landing page with a navigation menu and welcome panel.
- **📌 Executive Summary** — Single-screen KPI view: Total Revenue, Bookings, Flights, Passengers, Arrivals, and Cancellation Rate, with a revenue trend line and aircraft performance chart.
- **💰 Revenue Overview** — Revenue broken down by aircraft model, by city, by fare class, and by airport (funnel chart) — answering "where is the money coming from?"
- **🛫 Flights Analysis** — Operational view with gauge visuals for Scheduled / Arrived / Cancelled flights and On-Time Performance %, plus route and aircraft-level flight volume.
- **🧍 Passenger Analysis** — Passenger volumes by city and aircraft, fare-class distribution, load factor, and weekly passenger trends.
- **🔎 Drillthrough (hidden page)** — Airport-level detail page reached from any of the three analysis pages, pre-filtered to the selected airport, with a Back button to return.

---

## 🧭 Navigation & Interactivity

- **Custom bookmark-driven navigation**: Every page has its own image-based nav bar — 6 bookmarks (Home, Executive Summary, Revenue, Flights, Passengers, Airport) wired to icon visuals, giving the report an app-like feel rather than relying on default page tabs.
- **Drillthrough**: Action buttons on Revenue, Flights, and Passenger pages route into a shared Airport drillthrough page, automatically filtered to the selected airport/route.
- **Button-style slicers**: Used consistently across pages for fast month-level filtering.

---

## 🛠️ Skills Demonstrated

Relational data modeling from a normalized, multi-table source · Power Query (M) transformations · Custom date table construction · Advanced DAX (`CALCULATE`, `USERELATIONSHIP`, `DATEADD`, `SUMMARIZE`, VAR/RETURN patterns) · Bi-directional & role-playing relationships · Bookmark-based navigation design · Drillthrough page design · Multi-page executive dashboard storytelling


---

## 👤 Author

**Arsalan Zafar**
BBA (Finance) | Business Analytics — Air University, Islamabad
Power BI · DAX · SQL · Excel · Financial Modeling
