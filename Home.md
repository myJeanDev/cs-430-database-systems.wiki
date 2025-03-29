# Project write up

## Overview
This assignment’s goal is to gain hands-on experience with PostgreSQL, ODBC, and JDBC. The project is based on the airport scenario introduced in Assignment 1.

In this assignment, we introduce managers as a new disjoint specialization of employees. Managers use a web application to manage employees, airplanes, and view airplane test results, while technicians use a standalone application to record airplane tests.

You will develop a database-driven airport management system by implementing the database schema and integrating it with two applications:

A web-based management application (Python + Flask + ODBC/PostgreSQL)

An airplane test application (Java + JDBC/PostgreSQL)

This assignment consists of three parts:

Database Setup: Implement a PostgreSQL database based on the provided relational model (20 points).

Python Web-Based Application: Complete the database integration for the web-based management system using ODBC (50 points).

Java Application: Complete the database integration for the Java application using JDBC (30 points).

You are given incomplete code for the Python and Java applications. If the `ODBC/JDBC/PostgreSQL` integration and SQL queries are correctly implemented, both applications should work without modifications to the HTML templates or Python/Java code logic. The source files `manager_app.py` and `AirplaneTestApp.java` have comments with instructions on where to add/modify code.

## Part 1: Database Implementation in PostgreSQL
![relational_model](https://github.com/Willeujeans/cs-430-database-systems/blob/main/relational_model-1.png)
Tasks:
- Create the PostgreSQL database using the provided relational model (figure above).
- Define the tables, primary keys, and foreign keys.
- Ensure all required constraints (e.g., NOT NULL, CHECK, UNIQUE, FOREIGN KEY) are correctly implemented.
- Implement at least one stored procedure to enforce a business rule at the database level.

Deliverable: Submit an SQL script (create_database.sql) containing all the SQL commands to define the database and at least one stored procedure to implement a business rule. The script should not populate the database with data.
