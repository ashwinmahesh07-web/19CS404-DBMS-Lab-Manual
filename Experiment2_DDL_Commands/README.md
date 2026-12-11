<img width="661" height="318" alt="732027326-c5a2fe1c-e677-451c-aae3-a32956801c41" src="https://github.com/user-attachments/assets/5a1b71ec-bab7-43c1-8bae-b798ab4875ca" /># Experiment 2: DDL Commands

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

<img width="582" height="286" alt="732025413-9d1f43d5-0c83-4052-98fe-5d6cdf9d6db3" src="https://github.com/user-attachments/assets/6c58e9f6-970f-47e7-b18b-f7c1375a2bcc" />


```
 INSERT INTO Employee(EmployeeID,Name,Department,Salary)
SELECT EmployeeID,Name,Department,Salary
FROM Former_employees;
```

**Output:**

<img width="663" height="206" alt="732025746-59e6e7d6-f7d0-4be4-8a23-76b6beeda592" src="https://github.com/user-attachments/assets/f48388b8-8753-452e-8685-65c2530a37cb" />

**Question 2**
---
<img width="658" height="389" alt="732026631-2a177bed-c002-4e66-b657-d76cea86779d" src="https://github.com/user-attachments/assets/902a5d10-8593-47db-96d0-99bac311280b" />

```
INSERT INTO student_details(RollNo,Name,Gender,Subject,MARKS)
VALUES(205,'Olivia Green','F',NULL,NULL),
(207,'Liam Smith','M','Mathematic',85),
(208,'Sophia Johns','F','Science',NULL);
```

**Output:**

<img width="647" height="224" alt="732026843-14b0e9d7-7ce0-4807-a2ec-d9afdfcd2b98" src="https://github.com/user-attachments/assets/50040bd0-60ff-4f19-82ac-bba949b58be2" />

**Question 3**
---
<img width="655" height="330" alt="732026992-af436a9c-3fcb-403e-ace3-0293da04cc5f" src="https://github.com/user-attachments/assets/c564a4b9-5b2a-4eee-8b91-26cb9ee40e07" />

```
ALTER TABLE Student_details ADD MobileNumber NUMBER;
ALTER TABLE Student_details ADD Address VARCHAR(100);
```

**Output:**

<img width="661" height="318" alt="732027326-c5a2fe1c-e677-451c-aae3-a32956801c41" src="https://github.com/user-attachments/assets/f89c9841-d415-44cc-8158-ec3bb4de93f4" />

**Question 4**
---
<img width="660" height="365" alt="732027555-ea4d5b1b-f129-4cee-aeca-4e5bf2e10afe" src="https://github.com/user-attachments/assets/658ddc7d-50fc-439f-b0dc-9e3299949b8f" />

```
CREATE TABLE item(
    item_id TEXT primary KEY,
    item_desc TEXT NOT NULL,
    rate INTEGER NOT NULL,
    icom_id TEXT(4),
    FOREIGN KEY(icom_id) REFERENCES company(com_id) ON UPDATE SET NULL ON DELETE SET NULL
);

```

**Output:**

<img width="646" height="278" alt="732027999-8cc28636-6194-4d71-aefc-c2c3b857d168" src="https://github.com/user-attachments/assets/43c8a2e0-3452-4204-ba36-c3d537a8517d" />

**Question 5**
---
<img width="659" height="422" alt="732028183-0890c575-3558-43e6-998b-235889b6cd15" src="https://github.com/user-attachments/assets/20dff8c0-f28a-41ae-b2f0-82262b25aa56" />

```sql
 ALTER TABLE customer
RENAME COLUMN city TO location;
```

**Output:**

<img width="630" height="250" alt="732028525-3ca56c1b-462b-41c2-a22d-bc9809b4bd99" src="https://github.com/user-attachments/assets/69dbe043-55af-420b-aad6-3ff104b98419" />

**Question 6**
---
<img width="641" height="218" alt="732028629-fb0c8064-5a23-499d-90d1-ac6d97b330c6" src="https://github.com/user-attachments/assets/50068971-cab3-4dfe-a599-14462c6419be" />

```sql
-- INSERT INTO Products(ProductID,Name,Category)
VALUES (104,'Tablet','Electronics');
```

**Output:**

<img width="652" height="237" alt="732028863-b5870654-dd79-4f69-b21a-b4daa4a65e07" src="https://github.com/user-attachments/assets/f4b1d07b-8c6b-4bf3-9cd5-e8991c5c08a5" />

**Question 7**
---
<img width="654" height="348" alt="732028984-b847b097-02c4-4964-8e33-108e4e9b3ff3" src="https://github.com/user-attachments/assets/640ebd7c-6b99-465a-bc2c-274f6ed66170" />

```sql
-- CREATE TABLE item(
  item_id TEXT PRIMARY KEY,
  item_desc TEXT NOT NULL,
  rate INTEGER NOT NULL,
  icom_id VARCHAR(4),
  FOREIGN KEY(icom_id) REFERENCES company (com_id) ON UPDATE CASCADE ON DELETE CASCADE
);

```

**Output:**

<img width="646" height="271" alt="732029262-39300a10-d663-4dfb-b824-13b0bdae113c" src="https://github.com/user-attachments/assets/8c24f954-86ab-4cc0-a12f-79531d5b17be" />

**Question 8**
---
<img width="637" height="311" alt="732029378-678c64b6-3378-484d-bbd7-f04fe61ee61c" src="https://github.com/user-attachments/assets/c4fe4658-9b89-4185-a56b-5d0011bc219c" />

```sql
---CREATE TABLE Tasks(
    TaskID INTEGER,
    TaskName TEXT,
    DueDate DATE
);
```

**Output:**

<img width="659" height="269" alt="732029762-e0253034-ccf3-46e3-af42-630b8705c4b0" src="https://github.com/user-attachments/assets/fd3fd6ac-d66f-486b-909d-ce94b0c53d6c" />

**Question 9**
---
<img width="661" height="283" alt="732029923-3dde654b-032e-4b25-bac4-a1556727ffa0" src="https://github.com/user-attachments/assets/d49f6b04-cd28-41f2-ad38-968b17349e9f" />

```sql
-- CREATE TABLE Department(
 DepartmentID INTEGER PRIMARY KEY,
 DepartmentName TEXT UNIQUE NOT NULL,
 Location TEXT

);
```

**Output:**

<img width="643" height="218" alt="732030137-e4a9baf1-a948-427a-8964-0803fb541bea" src="https://github.com/user-attachments/assets/deb7ad8f-f474-4003-984c-0248afa3444b" />

**Question 10**
---
<img width="648" height="291" alt="732030275-15374ced-c5e2-4d0c-a967-0741c5485a2f" src="https://github.com/user-attachments/assets/8470b2fd-f8cd-45db-80e1-d82fa440ea41" />

```sql
-- CREATE TABLE Bonuses(
     BonusID INTEGER PRIMARY KEY,
     EmployeeID INTEGER,
     BonusAmount REAL CHECK (BonusAmount>0),
     BonusDate DATE,
     Reason TEXT NOT NULL,
     FOREIGN KEY (EmployeeID)REFERENCES Employees(EmployeeID)
);
```

**Output:**

<img width="654" height="258" alt="732030558-b8676188-0ccb-4180-9397-3fcea8502f9b" src="https://github.com/user-attachments/assets/04fa4d3e-a406-4ac1-99fd-82159f8e8102" />

## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
