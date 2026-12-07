# Experiment 2: DDL Commands
##Name: R S Kanishka
##Reg No:212225230128
## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
Create a table named Products with the following constraints: ProductID as INTEGER should be the primary key. ProductName as TEXT should be unique and not NULL. Price as REAL should be greater than 0. StockQuantity as INTEGER should be non-negative.
```
-- create table Products(
ProductID integer primary key,
ProductName text not null unique,
Price real check(Price>0),
StockQuantity integer check(StockQuantity>=0)
);
```

**Output:**

<img width="1241" height="847" alt="image" src="https://github.com/user-attachments/assets/7921281d-6979-497c-a063-83ad32479382" />


**Question 2**
Write a SQL Query for inserting the below values in the table Customers

ID NAME AGE ADDRESS SALARY

1 Ramesh 32 Ahmedabad 2000 2 Khilan 25 Delhi 1500 3 Kaushik 23 Kota 2000
```
insert into Customers(ID,NAME,AGE,ADDRESS,SALARY)
values(1,"Ramesh",32,"Ahmedabad",2000),(2,"Khilan",25,"Delhi",1500),(3,"Kaushik",23,"Kota",2000)
```
**Output:**
<img width="1240" height="850" alt="image" src="https://github.com/user-attachments/assets/9fb5b8d9-cd42-4f18-a81d-c537123a8f78" />



**Question 3**
Write a SQL Query to change the name of attribute "name" to "first_name" and add mobilenumber as number ,DOB as Date in the table Companies.
```
alter table Companies rename column name to first_name;
alter table Companies add mobilenumber number;
alter table Companies add column DOB Date;
```

**Output:**
<img width="1240" height="847" alt="image" src="https://github.com/user-attachments/assets/7be92774-1409-4494-b2cf-e55b5343da9f" />

**Question 4**
Write a SQL query to Add a new column Mobilenumber as number in the Student_details table.

Sample table: Student_details

cid name type notnu dflt_value pk
0 RollNo int 0 1 1 Name VARCHAR(100) 1 0 2 Gender TEXT 1 0 3 Subject VARCHAR(30) 0 0 4 MARKS INT (3) 0 0
```
alter table Student_details add column Mobilenumber number;
```
**Output:**

<img width="1209" height="845" alt="image" src="https://github.com/user-attachments/assets/b9ce5976-9e37-4190-9fda-7579dd2742e9" />


**Question 5**
Create a table named Customers with the following columns:

CustomerID as INTEGER Name as TEXT Email as TEXT JoinDate as DATETIME
```
create table Customers(
CustomerID INTEGER,
Name TEXT,
Email TEXT,
JoinDate DATETIME);
```
**Output:**

<img width="1208" height="853" alt="image" src="https://github.com/user-attachments/assets/a5ec263f-7795-4413-90be-0647c7ccd337" />


**Question 6**
create a table named jobs including columns job_id, job_title, min_salary and max_salary, and make sure that, the default value for job_title is blank and min_salary is 8000 and max_salary is NULL will be entered automatically at the time of insertion if no value assigned for the specified columns.
```
create table jobs(
job_id,
job_title default"",
min_salary integer default 8000,
max_salary integer);
```
**Output:**

<img width="1215" height="848" alt="image" src="https://github.com/user-attachments/assets/f76fb4d0-ee61-484d-9e11-60b4ecdadf89" />


**Question 7**
Create a table named Shipments with the following constraints: ShipmentID as INTEGER should be the primary key. ShipmentDate as DATE. SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID). OrderID as INTEGER should be a foreign key referencing Orders(OrderID).
```
create table Shipments (
ShipmentID integer primary key,
ShipmentDate date,
SupplierID integer,
OrderID integer,
FOREIGN KEY (SupplierID) references Suppliers(SupplierID),
FOREIGN KEY (OrderID) references Orders(OrderID)
);
```
**Output:**

<img width="1238" height="851" alt="image" src="https://github.com/user-attachments/assets/2a4ff7ce-7b92-45ee-bc37-b58b49ccd5f9" />


**Question 8**
Insert the below data into the Employee table, allowing the Department and Salary columns to take their default values.

EmployeeID Name Position

4 Emily White Analyst

Note: The Department and Salary columns will use their default values.
```
insert into Employee(EmployeeID,Name,Position)
values(4,"Emily White","Analyst");
```
**Output:**

<img width="1214" height="848" alt="image" src="https://github.com/user-attachments/assets/4615cb72-71dc-44ed-9ccf-146dae7d53e3" />


**Question 9**
Create a table named Invoices with the following constraints: InvoiceID as INTEGER should be the primary key. InvoiceDate as DATE. Amount as REAL should be greater than 0. DueDate as DATE should be greater than the InvoiceDate. OrderID as INTEGER should be a foreign key referencing Orders(OrderID).


```
create table Invoices(
InvoiceID integer primary key,
InvoiceDate fate,
Amount real check(Amount>0),
DueDate date check(DueDate>InvoiceDate),
OrderID integer,
foreign key (OrderID) references Orders(OrderID));
```
**Output:**

<img width="1236" height="846" alt="image" src="https://github.com/user-attachments/assets/9bf0d503-eaf3-44c7-80e9-5f01745fa87b" />


**Question 10**
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished
```
insert into Books select * from Out_of_print_books
```
**Output:**

<img width="1241" height="845" alt="image" src="https://github.com/user-attachments/assets/cb89068e-348d-4376-a06b-578b4ae81a75" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
