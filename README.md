# Employee Management System (Java + JDBC + MySQL)

## 📌 Description
A console-based Java application to manage employee records. 
This project demonstrates CRUD operations using JDBC with MySQL, 
showcasing Java programming skills for real-world applications.

## 🚀 Features
- Add new employees
- View all employee records
- Uses PreparedStatement for security
- JDBC database connectivity

## 🛠️ Technologies Used
- Java 8+
- MySQL
- JDBC API

## ⚙️ Database Setup
Run the following SQL commands to set up the database:
```sql
CREATE DATABASE companydb;
USE companydb;
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    salary DOUBLE
);
```

## ▶️ How to Run
1. Clone the repository
2. Set your MySQL username & password in `DBConnection` class
3. Compile and run:
```bash
javac EmployeeManagementSystem.java
java EmployeeManagementSystem
```

## 📸 Sample Output
```
1. Add Employee
2. View Employees
3. Exit
Choose an option: 1
Enter ID: 101
Enter Name: John
Enter Department: IT
Enter Salary: 50000
✅ Employee Added Successfully!
```

---
📌 **Author:** Swati Tomer
