# BookCycle — Library Management System

A desktop library management application built with **Java (Swing)** and **MySQL** using JDBC. It provides a graphical interface for browsing book catalogues, managing item statuses, adding records, and viewing library reports.

## Project Structure

- `BookCycle.java` — Main Java Swing desktop application and UI panels
- `TestConnection.java` — Utility class to verify MySQL database connectivity
- `catalogue.sql` — SQL schema and initial library catalogue dataset
- `lib/mysql-connector-j.jar` — MySQL JDBC driver

## Prerequisites

- **Java Development Kit (JDK 11 or higher)** (`java` and `javac` available in your system PATH)
- **MySQL Server** installed and running locally

## How to Run Locally

### 1. Clone the Repository
```bash
git clone https://github.com/pathaniaaarav9/Library-mamangement-System
cd library-mgmt
```

### 2. Configure Database Credentials
Open `TestConnection.java` and `BookCycle.java` and confirm that the JDBC connection URL (`jdbc:mysql://localhost:3306/<database_name>`), username, and password match your local MySQL server credentials.

### 3. Set Up the MySQL Database
Import `catalogue.sql` into your local MySQL instance:
```bash
mysql -u root -p < catalogue.sql
```
*(If `catalogue.sql` does not create the database automatically, log into MySQL with `mysql -u root -p`, run `CREATE DATABASE <database_name>; USE <database_name>;`, and then execute `SOURCE catalogue.sql;`.)*

### 4. Compile the Application
Compile the Java files with the MySQL Connector JAR included in the classpath:

- **macOS / Linux:**
  ```bash
  javac -cp ".:lib/mysql-connector-j.jar" TestConnection.java BookCycle.java
  ```

- **Windows (Command Prompt / PowerShell):**
  ```cmd
  javac -cp ".;lib/mysql-connector-j.jar" TestConnection.java BookCycle.java
  ```

### 5. Test Database Connectivity
Run `TestConnection` first to verify that Java can connect to MySQL:

- **macOS / Linux:**
  ```bash
  java -cp ".:lib/mysql-connector-j.jar" TestConnection
  ```

- **Windows (Command Prompt / PowerShell):**
  ```cmd
  java -cp ".;lib/mysql-connector-j.jar" TestConnection
  ```

### 6. Launch BookCycle
Once the database connection succeeds, launch the desktop application:

- **macOS / Linux:**
  ```bash
  java -cp ".:lib/mysql-connector-j.jar" BookCycle
  ```

- **Windows (Command Prompt / PowerShell):**
  ```cmd
  java -cp ".;lib/mysql-connector-j.jar" BookCycle
  ```
