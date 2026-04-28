# 🚗 Car Rental System with MySQL

A robust and efficient **Car Rental System** built using **C++** and **MySQL**. This application allows users to manage car inventory, check availability in real-time, and process rentals with automated database updates.

[![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)

---

## 🌟 Features

- **Real-time Inventory**: Fetches and displays the latest car data directly from a MySQL database.
- **Availability Tracking**: Automatically checks if a car is available before allowing a rental.
- **Automated Updates**: Updates the database status instantly when a car is rented.
- **Clean Interface**: Console-based UI with clear navigation and feedback.
- **Persistent Storage**: All car data, including rental status, is stored securely in MySQL.

---

## 🛠️ Tech Stack

- **Language**: C++
- **Database**: MySQL 8.0+
- **API**: MySQL C API (Connector/C)
- **OS**: Windows (Uses `windows.h` for system commands and delays)

---

## 🚀 Getting Started

### 1. Prerequisites

Before you begin, ensure you have the following installed:
- [MySQL Server](https://dev.mysql.com/downloads/installer/)
- A C++ Compiler (e.g., MinGW, MSVC)
- [MySQL Connector/C++](https://dev.mysql.com/downloads/connector/cpp/) (or the C API headers)

### 2. Database Setup

1. Open your MySQL Command Line Client or a tool like MySQL Workbench.
2. Create the database:
   ```sql
   CREATE DATABASE mydb;
   USE mydb;
   ```
3. Create the `cars` table:
   ```sql
   CREATE TABLE cars (
       Serial INT PRIMARY KEY,
       Brand VARCHAR(50),
       Model VARCHAR(50),
       Rent INT,
       Avail BOOLEAN
   );
   ```

### 3. Configure the Code

Open `car-rental-with mysql.cpp` and update the MySQL credentials with your own:

```cpp
const char* HOST = "localhost";
const char* USER = "root";
const char* PW = "your_password_here"; // Update this
const char* DB = "mydb";
```

### 4. Compilation

To compile the project, you need to link the MySQL libraries. If using **g++** on Windows, the command looks like this:

```bash
g++ "car-rental-with mysql.cpp" -o CarRentalSystem -L"C:\Path\To\MySQL\Lib" -lmysql -I"C:\Path\To\MySQL\Include"
```
*(Replace the paths with your actual MySQL installation paths)*

---

## 🎮 How to Use

1. **Run the Application**: Execute the compiled `CarRentalSystem.exe`.
2. **View Inventory**: The system will display all available cars from the database.
3. **Rent a Car**: 
   - Select option `1`.
   - Enter the **Serial Number** of the car you wish to rent.
4. **Confirmation**: If available, the car will be booked, and the database will be updated to reflect it's no longer available.

---

