# Airline Reservation and Flight Management System – SQL Case Study

## 1. Project Overview

This project is based on an **Airline Reservation and Flight Management System** developed using MySQL. It focuses on managing airline details, airport information, passenger records, flight schedules, and ticket bookings.

The case study demonstrates SQL concepts such as DDL, DML, filtering, aggregate functions, joins, subqueries, CASE statements, CTEs, and window functions.

## 2. Objectives

- Create and manage relational database tables.
- Establish Primary Key and Foreign Key relationships.
- Insert, update, and delete records.
- Retrieve information using SQL queries.
- Perform JOIN operations across multiple tables.
- Analyze booking revenue and passenger spending.
- Apply advanced SQL concepts for business analysis.

## 3. Tools and Technologies

- **Database:** MySQL
- **IDE:** MySQL Workbench
- **Language:** SQL

## 4. Database Design

**Database Name:** `AIRLINE_DB`

The database consists of five tables:

| Table Name | Description |
|---|---|
| AIRLINES | Stores airline details |
| AIRPORTS | Stores airport and location details |
| PASSENGERS | Stores passenger information |
| FLIGHTS | Stores flight schedules and ticket prices |
| BOOKINGS | Stores passenger booking details |

### Table Relationships

- `FLIGHTS.AIRLINE_ID` → `AIRLINES.AIRLINE_ID`
- `FLIGHTS.SOURCE_AIRPORT_ID` → `AIRPORTS.AIRPORT_ID`
- `FLIGHTS.DESTINATION_AIRPORT_ID` → `AIRPORTS.AIRPORT_ID`
- `BOOKINGS.PASSENGER_ID` → `PASSENGERS.PASSENGER_ID`
- `BOOKINGS.FLIGHT_ID` → `FLIGHTS.FLIGHT_ID`

### Database Schema

<img width="816" height="531" alt="image" src="https://github.com/user-attachments/assets/7bddb904-e9a1-4839-890a-1649f80296f8" />

## 5. SQL Operations Performed

### DDL – Data Definition Language

The following commands were used to create and modify database structures:

- `CREATE DATABASE`
- `CREATE TABLE`
- `ALTER TABLE`
- `TRUNCATE TABLE`
- `DROP TABLE`

### DML – Data Manipulation Language

The following commands were used to manage records:

- `INSERT INTO`
- `UPDATE`
- `DELETE`

### DQL – Data Query Language

The `SELECT` statement was used to retrieve records from all five tables.

**Note:** In the original SQL script, `TRUNCATE TABLE BOOKINGS` and `DROP TABLE BOOKINGS` appear before the booking records are inserted. For normal execution of the complete case study, keep these destructive demonstration commands separate or comment them out. Otherwise, the later booking inserts and practical queries will fail because the table has been dropped.

---

# 6. Practical SQL Questions and Solutions

The following 10 questions cover basic to advanced SQL concepts.

## Q1. Display all passenger details whose nationality is India.

**Concepts:** SELECT, WHERE clause

```sql
SELECT *
FROM PASSENGERS
WHERE COUNTRY = 'India';
```

**Output Screenshot:**

<img width="607" height="265" alt="s1" src="https://github.com/user-attachments/assets/593c21dc-1334-435e-9e54-b47d75d6b438" />


**Conclusion:** Retrieved passenger records based on their nationality using the WHERE clause.

---

## Q2. Display all flights whose ticket price is greater than ₹5,000.

**Concepts:** SELECT, WHERE, Comparison Operator

```sql
SELECT *
FROM FLIGHTS
WHERE TICKET_PRICE > 5000;
```

**Output Screenshot:**

<img width="1060" height="220" alt="s2" src="https://github.com/user-attachments/assets/cc3c596e-639d-444a-b8f7-17375ab52b39" />


**Conclusion:** Identified flights with ticket prices exceeding ₹5,000 using a comparison operator.

---

## Q3. Display passenger names along with their flight numbers and booking status.

**Concepts:** INNER JOIN, Multiple Table Joins

```sql
SELECT
    P.PASSENGER_NAME,
    F.FLIGHT_NUMBER,
    B.BOOKING_STATUS
FROM PASSENGERS P
INNER JOIN BOOKINGS B
    ON P.PASSENGER_ID = B.PASSENGER_ID
INNER JOIN FLIGHTS F
    ON B.FLIGHT_ID = F.FLIGHT_ID;
```

**Output Screenshot:**

<img width="662" height="313" alt="s3" src="https://github.com/user-attachments/assets/5130446e-4426-45da-bd85-023d8d4a6c66" />


**Conclusion:** Combined passenger, booking, and flight information using INNER JOIN operations.

---

## Q4. Find the total number of bookings for each flight.

**Concepts:** LEFT JOIN, COUNT(), GROUP BY, ORDER BY

```sql
SELECT
    F.FLIGHT_NUMBER,
    COUNT(B.BOOKING_ID) AS TOTAL_BOOKINGS
FROM FLIGHTS F
LEFT JOIN BOOKINGS B
    ON F.FLIGHT_ID = B.FLIGHT_ID
GROUP BY F.FLIGHT_ID, F.FLIGHT_NUMBER
ORDER BY TOTAL_BOOKINGS DESC;
```

**Output Screenshot:**

<img width="612" height="252" alt="s4" src="https://github.com/user-attachments/assets/d9be0e7a-d804-4b3f-bc57-1889f0b6645c" />


**Conclusion:** Calculated the total bookings for each flight, including flights without bookings, using LEFT JOIN and COUNT().

---

## Q5. Display passenger names, airline names, flight numbers, and payment amounts for confirmed bookings.

**Concepts:** Multiple INNER JOINs, WHERE clause

```sql
SELECT
    P.PASSENGER_NAME,
    A.AIRLINE_NAME,
    F.FLIGHT_NUMBER,
    B.PAYMENT_AMOUNT
FROM PASSENGERS P
JOIN BOOKINGS B
    ON P.PASSENGER_ID = B.PASSENGER_ID
JOIN FLIGHTS F
    ON B.FLIGHT_ID = F.FLIGHT_ID
JOIN AIRLINES A
    ON F.AIRLINE_ID = A.AIRLINE_ID
WHERE B.BOOKING_STATUS = 'Confirmed';
```

**Output Screenshot:**

<img width="602" height="290" alt="s5" src="https://github.com/user-attachments/assets/369a2243-0538-4a8d-8a8d-1a870b6937a3" />


**Conclusion:** Retrieved confirmed booking details by joining four related tables and filtering records by booking status.

---

## Q6. Calculate the total confirmed booking revenue generated by each airline.

**Concepts:** SUM(), GROUP BY, ORDER BY, JOIN

```sql
SELECT
    A.AIRLINE_NAME,
    SUM(B.PAYMENT_AMOUNT) AS TOTAL_REVENUE
FROM AIRLINES A
JOIN FLIGHTS F
    ON A.AIRLINE_ID = F.AIRLINE_ID
JOIN BOOKINGS B
    ON F.FLIGHT_ID = B.FLIGHT_ID
WHERE B.BOOKING_STATUS = 'Confirmed'
GROUP BY A.AIRLINE_ID, A.AIRLINE_NAME
ORDER BY TOTAL_REVENUE DESC;
```

**Output Screenshot:**

<img width="603" height="163" alt="s6" src="https://github.com/user-attachments/assets/f904dae2-35b0-4039-8cb7-2ffc710c51f5" />


**Conclusion:** Analyzed airline-wise confirmed booking revenue using SUM() and GROUP BY to identify revenue contributions.

---

## Q7. Find passengers who have booked flights with ticket prices greater than the average ticket price of all flights.

**Concepts:** Subquery, AVG(), JOIN

```sql
SELECT
    P.PASSENGER_NAME,
    F.FLIGHT_NUMBER,
    F.TICKET_PRICE
FROM PASSENGERS P
JOIN BOOKINGS B
    ON P.PASSENGER_ID = B.PASSENGER_ID
JOIN FLIGHTS F
    ON B.FLIGHT_ID = F.FLIGHT_ID
WHERE F.TICKET_PRICE >
    (SELECT AVG(TICKET_PRICE)
     FROM FLIGHTS);
```

**Output Screenshot:**

<img width="612" height="145" alt="s7" src="https://github.com/user-attachments/assets/9b49a2bb-fb6d-4627-97a7-c3d43cdb3080" />


**Conclusion:** Used a subquery with AVG() to identify passengers associated with flights priced above the overall average ticket price.

---

## Q8. Find the passenger who has spent the highest total amount on confirmed bookings.

**Concepts:** SUM(), GROUP BY, ORDER BY, LIMIT

```sql
SELECT
    P.PASSENGER_NAME,
    SUM(B.PAYMENT_AMOUNT) AS TOTAL_SPENDING
FROM PASSENGERS P
JOIN BOOKINGS B
    ON P.PASSENGER_ID = B.PASSENGER_ID
WHERE B.BOOKING_STATUS = 'Confirmed'
GROUP BY P.PASSENGER_ID, P.PASSENGER_NAME
ORDER BY TOTAL_SPENDING DESC
LIMIT 1;
```

**Output Screenshot:**

<img width="763" height="90" alt="s8" src="https://github.com/user-attachments/assets/385d3cd0-9430-47bf-a582-ad491ffc0646" />


**Conclusion:** Identified the highest-spending passenger by calculating total confirmed booking payments and sorting the results in descending order.

---

## Q9. Display flight numbers, source cities, destination cities, and classify flights as Domestic or International.

**Concepts:** CASE Statement, JOIN, Conditional Logic

```sql
SELECT
    F.FLIGHT_NUMBER,
    A1.CITY AS SOURCE_CITY,
    A2.CITY AS DESTINATION_CITY,
    CASE
        WHEN A1.COUNTRY = A2.COUNTRY
            THEN 'Domestic'
        ELSE 'International'
    END AS FLIGHT_TYPE
FROM FLIGHTS F
JOIN AIRPORTS A1
    ON F.SOURCE_AIRPORT_ID = A1.AIRPORT_ID
JOIN AIRPORTS A2
    ON F.DESTINATION_AIRPORT_ID = A2.AIRPORT_ID;
```

**Output Screenshot:**

<img width="613" height="250" alt="s9" src="https://github.com/user-attachments/assets/88cfe7c5-8fcb-4dbd-890c-654b43deb656" />


**Conclusion:** Classified flights as domestic or international by comparing the countries of their source and destination airports using a CASE statement.

---

## Q10. Rank airlines based on their total confirmed booking revenue.

**Concepts:** CTE, DENSE_RANK(), Window Function, Aggregate Function

```sql
WITH AIRLINE_REVENUE AS (
    SELECT
        A.AIRLINE_ID,
        A.AIRLINE_NAME,
        SUM(B.PAYMENT_AMOUNT) AS TOTAL_REVENUE
    FROM AIRLINES A
    JOIN FLIGHTS F
        ON A.AIRLINE_ID = F.AIRLINE_ID
    JOIN BOOKINGS B
        ON F.FLIGHT_ID = B.FLIGHT_ID
    WHERE B.BOOKING_STATUS = 'Confirmed'
    GROUP BY A.AIRLINE_ID, A.AIRLINE_NAME
)
SELECT
    AIRLINE_NAME,
    TOTAL_REVENUE,
    DENSE_RANK() OVER (
        ORDER BY TOTAL_REVENUE DESC
    ) AS REVENUE_RANK
FROM AIRLINE_REVENUE;
```

**Output Screenshot:**

<img width="556" height="155" alt="s10" src="https://github.com/user-attachments/assets/1fb97a3b-ad30-48ae-8a60-f981ce9464fa" />


**Conclusion:** Ranked airlines according to their confirmed booking revenue using a Common Table Expression (CTE) and DENSE_RANK() window function.

---

# 7. Key SQL Concepts Practiced

| SQL Concept | Application |
|---|---|
| DDL | Creating and modifying tables |
| DML | Inserting, updating, and deleting records |
| WHERE | Filtering records |
| INNER JOIN | Combining related records |
| LEFT JOIN | Including unmatched flight records |
| GROUP BY | Grouping records for analysis |
| COUNT() | Counting bookings |
| SUM() | Calculating revenue and spending |
| AVG() | Finding average ticket price |
| Subquery | Comparing ticket prices with the average |
| CASE | Classifying flights |
| CTE | Organizing a revenue calculation |
| DENSE_RANK() | Ranking airlines |

# 8. Conclusion

This SQL case study provided practical experience in designing and managing a relational database for an Airline Reservation and Flight Management System. It strengthened my understanding of SQL fundamentals, table relationships, joins, aggregate functions, subqueries, conditional statements, and advanced analytical queries.

The analysis also demonstrated how SQL can be used to retrieve meaningful business insights, such as flight booking counts, airline revenue, passenger spending, and flight classifications.

---
## Author

**Nikita Das**

- [GitHub](https://github.com/nikitadas286)
- [LinkedIn](https://www.linkedin.com/in/nikita-laki-das-91786b2b3/)
