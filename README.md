# India Telecom Recharge Analytics

## Project Overview

This project analyzes India's prepaid telecom recharge market through pricing, affordability, future price scenarios, tariff hike impact, and operator-wise market presence.

The analysis compares telecom operators such as Jio, Airtel, Vi, BSNL, and MTNL using metrics like average plan price, cost per day, cost per GB, tariff hike percentage, income burden, and wireless subscriber presence by telecom circle.

The goal of this project is to study telecom recharge pricing not only as a business issue, but also as a digital affordability issue.

---

## Business Problem

Mobile connectivity in India is now connected with UPI payments, education, job search, government services, identity verification, and daily communication.

As recharge prices increase, prepaid users may experience higher affordability pressure, especially students, rural households, gig workers, and low-income users.

This project answers:

- Which operator provides better recharge value?
- Which operator had higher tariff hikes?
- Which income groups are most affected by recharge prices?
- What happens if prices increase again in the future?
- Which operator has stronger market presence across telecom circles?

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Power BI
- Excel
- SQL
- Canva

---

## Dataset Used

The project uses structured datasets covering:

- Prepaid telecom recharge plans
- Tariff hike comparison
- Affordability by income segment
- Future price hike scenarios
- TRAI-based wireless subscriber presence by telecom circle

Subscriber presence is used as a proxy for market reach and does not represent exact tower-level signal coverage.

---

## Dashboard Pages

### 1. Summary Dashboard

Provides a consolidated view of plan pricing, cost per day, cost per GB, income burden, future scenario impact, and telecom market presence.

### 2. Executive Overview

Compares operators based on average plan price, cost per day, cost per GB, validity, and cheapest plans.

### 3. Tariff Hike Analysis

Compares old and new recharge prices and identifies operators and plans most affected by price hikes.

### 4. Affordability Analysis

Measures recharge cost as a percentage of monthly income across different user segments.

### 5. Future Price Scenario

Simulates 10%, 15%, 20%, and 25% future recharge price hike scenarios.

### 6. Network Reach & Market Presence

Uses TRAI-based wireless subscriber data to analyze operator presence across Indian telecom circles.

---

## Key Insights

- Cost per day and cost per GB provide better value comparison than plan price alone.
- BSNL appears as an affordability benchmark in several long-validity plans.
- Private operators show clear tariff hike impact in prepaid recharge plans.
- Students, rural households, and low-income users face the highest affordability burden.
- Future price hikes may increase the recurring cost of staying connected.
- Jio shows strong subscriber presence across telecom circles in the market presence dataset.
- Telecom pricing should be studied through pricing, affordability, and market presence together.

---

## Project Structure

```text
India Telecom Recharge Analytics/
│
├── data/
├── notebooks/
├── dashboard/
├── reports/
├── images/
├── README.md
├── requirements.txt
└── .gitignore