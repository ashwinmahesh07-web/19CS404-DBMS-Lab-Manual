Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--
<img width="653" height="293" alt="732035836-ef29564a-d45b-4dd6-a8b6-e977d6c2faf9" src="https://github.com/user-attachments/assets/9239d8a0-f6f8-4d01-aab4-4cdebe7b3381" />

```sql
-- UPDATE Products
SET quantity = quantity * 1.10;
```

**Output:**

<img width="640" height="447" alt="732036088-b97cc908-39bc-4808-8b79-3148abbadb4b" src="https://github.com/user-attachments/assets/60fa798d-6486-40e9-a1b2-41b2b798ccfb" />

**Question 2**
---
<img width="636" height="222" alt="732036304-1d50cde2-b2c2-4480-85c3-2604c2f2aea8" src="https://github.com/user-attachments/assets/b5311540-4165-4657-9330-3ddbbeedfbf8" />

```sql
--UPDATE Products
SET product_name='Grapefruit'
WHERE product_id=4;
```

**Output:**

<img width="653" height="244" alt="732036574-6dc2913d-95e6-449c-b659-120b68e49d24" src="https://github.com/user-attachments/assets/6b4cb706-82be-4bd7-8385-cfd1f0ef878c" />

**Question 3**
---
<img width="651" height="505" alt="732036629-948bc0e5-7814-493f-8a4c-ef5b1bc98a93" src="https://github.com/user-attachments/assets/580c5225-acb0-48ea-a71a-6e7b48e9619a" />

```sql
---- UPDATE employees
SET salary=salary*2
WHERE department_id=20
    AND job_id LIKE '%MAN';
```

**Output:**

<img width="636" height="277" alt="732036851-0ef11d41-d1c2-43e4-8f6e-16b22f8a7706" src="https://github.com/user-attachments/assets/f5188ca0-c335-4ef4-b199-c215d2390220" />

**Question 4**
---
<img width="650" height="298" alt="732036991-46b9e008-2aa4-4c65-b86f-d1d86788e60f" src="https://github.com/user-attachments/assets/8f13b301-1a9b-409c-a3a5-1085c4a51d94" />

```sql
-- UPDATE suppliers
SET supplier_name='A1 Suppliers'
WHERE supplier_id=8;
```

**Output:**

<img width="645" height="358" alt="732037226-d5c601d2-49eb-4a10-b968-6cf880dc5721" src="https://github.com/user-attachments/assets/f38ca397-426b-45e5-9d3d-dda180fbc352" />

**Question 5**
---
<img width="659" height="366" alt="732037334-a3515a91-b323-42da-afab-293f5a9382f1" src="https://github.com/user-attachments/assets/243dba7c-518e-49ab-9f1c-b91a4643c542" />

```sql
-- UPDATE suppliers
SET supplier_name=UPPER(supplier_name)
WHERE contact_person LIKE '%Singh%';
```

**Output:**

<img width="647" height="344" alt="732037547-596190f0-8f60-4adb-84f9-31111311d957" src="https://github.com/user-attachments/assets/436ea292-9bf8-4276-ba08-883fddaa55ca" />

**Question 6**
---
<img width="655" height="176" alt="732037712-69fa1e52-f105-4d2d-82a6-4e72a2e7cf34" src="https://github.com/user-attachments/assets/083e0c9c-bcfc-4667-8720-46d5f267cbad" />

```sql
-- -- DELETE FROM Doctors
WHERE specialization='Pediatrics'
    AND first_name = 'Michael';
```

**Output:**

<img width="645" height="323" alt="732038006-63cc614e-6219-437f-91ed-d9264c3bcbf6" src="https://github.com/user-attachments/assets/0c2664b0-b57c-4fb5-940a-d907d218b742" />

**Question 7**
---
<img width="647" height="364" alt="732038238-f091882c-bf1a-45c5-b21a-745586ac223f" src="https://github.com/user-attachments/assets/221d7922-2d25-45cd-b4d9-930df703d49f" />

```sql
-- DELETE FROM Customer
WHERE GRADE %2!=0;
```

**Output:**

<img width="646" height="327" alt="732038682-5bb92449-5f28-45bb-a9e1-886665204d6e" src="https://github.com/user-attachments/assets/443fd4e4-d728-4218-a170-673a2a51e304" />

**Question 8**
---
<img width="651" height="403" alt="732038806-8f207298-20a0-45eb-a901-aeea65c44435" src="https://github.com/user-attachments/assets/1e16cad7-4f92-4986-992e-f690084886fa" />

```sql
-- DELETE FROM Customer 
WHERE (GRADE>2 AND  PAYMENT_AMT<(SELECT AVG(PAYMENT_AMT) FROM Customer))
    OR OUTSTANDING_AMT>8000;
```

**Output:**

<img width="619" height="497" alt="732039019-ea6084cc-494b-4dfb-95a2-45efeb0e9f5e" src="https://github.com/user-attachments/assets/8e7c23a6-a9a2-42b0-b31b-141dd9767605" />

**Question 9**
---
<img width="653" height="458" alt="732039171-454c5ead-c353-489c-ba65-dea092250488" src="https://github.com/user-attachments/assets/d5e332e1-f0c0-4320-873a-ab035183cadf" />

```sql
-- DELETE FROM Customer
WHERE CUST_NAME LIKE '%Holmes%';
```

**Output:**

<img width="652" height="434" alt="732039361-30e824d7-df8b-42bd-bfba-130fa9a01027" src="https://github.com/user-attachments/assets/dd76d9f5-85d1-4bf9-a5cb-6fc1c5aa152b" />

**Question 10**
---
<img width="667" height="416" alt="732039531-9c68fd85-72a5-45d1-bbe6-04a0a267731b" src="https://github.com/user-attachments/assets/ac14b901-ac8d-4bad-9224-f25f35ae0e62" />

```sql
-- DELETE FROM Doctors
WHERE specialization IS NULL;
```

**Output:**

<img width="647" height="468" alt="732039805-4e07c100-a828-44ed-a0dc-ef8ed489d768" src="https://github.com/user-attachments/assets/8258f7a7-e0de-4172-92b7-ae7cfef56dd3" />

## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
