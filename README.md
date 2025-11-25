# -Billing-Management-Software (Core Java + JDBC)


## 📌 Overview
This project is part of the Review-1 submission.  
It demonstrates Core Java concepts, OOP principles, database design, and JDBC operations.

## 🚀 Features
- Add new bill
- View all bills
- Calculate total amount
- Store bill details in MySQL
- JDBC CRUD operations
- Layered architecture (Model → DAO → Service → UI)

## 📁 Project Structure
/src  
 ├── model/Bill.java  
 ├── dao/BillDAO.java  
 ├── dao/BillDAOImpl.java  
 ├── service/BillService.java  
 ├── utils/DBConnection.java  
 └── Main.java  

## 🧱 Database Schema
**Table: bills**

| Column | Type | Description |
|--------|------|-------------|
| id | INT | Primary Key |
| customerName | VARCHAR | Customer Name |
| itemName | VARCHAR | Item Purchased |
| quantity | INT | Quantity |
| price | DOUBLE | Unit Price |

## 🗄 SQL Script
```sql
CREATE TABLE bills (
  id INT PRIMARY KEY AUTO_INCREMENT,
  customerName VARCHAR(100),
  itemName VARCHAR(100),
  quantity INT,
  price DOUBLE
);
