# 🏨 Hotel Reservation Analysis | Power BI Dashboard

An interactive **Hotel Reservation Analysis Dashboard** developed using **Microsoft Power BI** to explore hotel bookings, guest behaviour, stay performance, room and staff operations, and operational issues.

The project brings together multiple hotel-related datasets and presents the information through a set of business-focused report pages. It is designed to help hotel stakeholders monitor reservation activity, understand guest and stay patterns, and identify areas that may require operational attention.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Objectives](#-business-objectives)
- [Dataset Overview](#-dataset-overview)
- [Project Workflow](#-project-workflow)
- [Dashboard Pages](#-dashboard-pages)
- [Tools and Technologies](#️-tools-and-technologies)
- [Repository Structure](#-repository-structure)
- [How to Use the Project](#-how-to-use-the-project)
- [Key Analytical Areas](#-key-analytical-areas)
- [Conclusion](#-conclusion)

---

## 📖 Project Overview

Hotel reservation data is generated across several business areas, including bookings, guests, hotels, rooms, staff, and stays. Reviewing these datasets separately can make it difficult to understand overall hotel performance and the relationships between reservation activity and day-to-day operations.

This project uses Power BI to bring these data sources together into an interactive reporting solution. The dashboard is organized into six analytical pages, allowing users to explore the hotel business from an executive, customer, booking, stay, and operational perspective.

**Project type:** Business Intelligence / Data Analytics  
**Domain:** Hospitality / Hotel Management  
**Primary tool:** Microsoft Power BI

---

## 🎯 Business Objectives

The main objectives of this project are to:

- Monitor overall hotel and reservation performance.
- Analyze booking demand and reservation trends.
- Understand guest behaviour and reservation patterns.
- Evaluate stay performance and booking status.
- Explore room and staff-related operational information.
- Identify operational issues that may affect hotel services.
- Present business information through interactive visuals and filters.
- Support informed decisions using a consolidated view of hotel data.

---

## 📂 Dataset Overview

The `Data/` folder contains the following CSV datasets:

| Dataset | Description |
|---|---|
| `bookings.csv` | Reservation and booking-related information. |
| `guests.csv` | Guest-related information associated with hotel reservations. |
| `hotels.csv` | Hotel/property information. |
| `rooms.csv` | Room details and room-related attributes. |
| `staff.csv` | Staff-related information for operational analysis. |
| `stays.csv` | Guest stay information and stay-related details. |

These datasets provide the foundation for analyzing reservation activity, guest behaviour, hotel details, room information, staffing, and stay performance.

> **Note:** Refer to the project documentation in the `Docs/` folder for the detailed dataset definitions, field descriptions, and project-specific methodology.

---

## 🔄 Project Workflow

The project follows a typical Power BI analytics workflow:

1. **Data collection** – Use the CSV files available in the `Data/` folder.
2. **Data preparation** – Load the datasets into Power BI and prepare them for analysis using Power Query.
3. **Data transformation** – Review data types, handle data-quality issues where required, and prepare the tables for reporting.
4. **Data modeling** – Establish appropriate relationships between the hotel, booking, guest, room, staff, and stay data.
5. **DAX calculations** – Create measures and calculations required for the report KPIs and visuals.
6. **Dashboard development** – Build report pages that organize the analysis into meaningful business areas.
7. **Insight exploration** – Use report filters and visuals to investigate hotel reservation and operational performance.

---

## 📊 Dashboard Pages

The Power BI report is organized into the following six pages. Preview images are stored in the `PowerBi_Report/` folder.

### 1. Executive Overview

Provides a high-level view of hotel reservation and business performance through summary KPIs and visuals.

**Focus areas:**
- Overall performance monitoring
- High-level booking and stay information
- Summary view for management

![Executive Overview](PowerBi_Report/Executive%20Overview.png)

### 2. Booking & Demand

Explores reservation activity and demand patterns.

**Focus areas:**
- Booking trends
- Reservation demand
- Booking distribution and patterns

![Booking and Demand](PowerBi_Report/Booking%20%26%20Demand.png)

### 3. Guest Behaviour

Focuses on guest-related patterns and characteristics.

**Focus areas:**
- Guest distribution
- Guest behaviour patterns
- Guest-related reservation analysis

![Guest Behaviour](PowerBi_Report/Guest%20Behaviour.png)

### 4. Stay Performance

Examines stay-related information and reservation outcomes.

**Focus areas:**
- Stay patterns
- Stay status
- Stay performance analysis

![Stay Performance](PowerBi_Report/Stay%20Performance.png)

### 5. Rooms & Staff

Provides an operational view of room and staff information.

**Focus areas:**
- Room-related analysis
- Staff information
- Hotel resource overview

![Rooms and Staff](PowerBi_Report/Rooms%20%26%20Staff.png)

### 6. Operations & Issues

Highlights operational information and areas that may require attention.

**Focus areas:**
- Operational monitoring
- Issue analysis
- Supporting hotel service and management decisions

![Operations and Issues](PowerBi_Report/Operations%20%26%20Issues.png)

---

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Data modeling, report development, and interactive visualization |
| **Power Query** | Data loading, cleaning, and transformation |
| **DAX** | Measures and analytical calculations |
| **CSV** | Source data format |

---

## 📁 Repository Structure

```text
Hotel_Reservation_Project/
│
├── Data/
│   ├── bookings.csv
│   ├── guests.csv
│   ├── hotels.csv
│   ├── rooms.csv
│   ├── staff.csv
│   └── stays.csv
│
├── Docs/
│   ├── Hotel_Reservation_PowerBI_Project_Documentation...
│   └── readme.md
│
├── PowerBi_Report/
│   ├── Booking & Demand.png
│   ├── Executive Overview.png
│   ├── Guest Behaviour.png
│   ├── Operations & Issues.png
│   ├── Rooms & Staff.png
│   └── Stay Performance.png
│
└── README.md
```

The Power BI report documentation and supporting project materials are maintained in the `Docs/` folder. Dashboard preview images are maintained in the `PowerBi_Report/` folder.

---

## ▶️ How to Use the Project

1. Open the [Hotel Reservation Project repository](https://github.com/yagnapriya24/PowerBI_Projects/tree/main/Hotel_Reservation_Project).
2. Download or clone the repository to your computer.
3. Open the Power BI report file, if included in the repository, using **Power BI Desktop**.
4. If prompted, update the source file paths to point to the CSV files in the `Data/` folder.
5. Refresh the data.
6. Navigate through the report pages to explore the different analytical areas.
7. Interact with the available slicers and filters to examine the data from different perspectives.

---

## 🔍 Key Analytical Areas

This project brings together six complementary areas of hotel analysis:

- **Executive reporting:** A consolidated view of hotel and reservation information.
- **Booking and demand analysis:** Understanding reservation activity and demand patterns.
- **Guest analysis:** Exploring guest-related patterns and characteristics.
- **Stay analysis:** Reviewing stay information and reservation outcomes.
- **Resource analysis:** Exploring rooms and staff information.
- **Operational analysis:** Reviewing operational information and potential issues.

The six-page structure is intended to make the report easier to navigate while keeping related business questions together.

---

## ✅ Conclusion

The Hotel Reservation Analysis project demonstrates how Power BI can be used to transform multiple hotel-related datasets into an interactive business intelligence report. By organizing the analysis into executive, booking, guest, stay, resource, and operational pages, the dashboard provides a structured way to explore hotel information and support data-driven decision-making.

---

**Project Repository:** [Hotel Reservation Project – GitHub](https://github.com/yagnapriya24/PowerBI_Projects/tree/main/Hotel_Reservation_Project)
