# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:

<img width="662" height="412" alt="732002796-b0107edf-910b-467a-a924-c83584f300b7" src="https://github.com/user-attachments/assets/328490f3-0e2f-49e6-aba9-3e0c639e097b" />


### Entities and Attributes

<img width="669" height="408" alt="732003005-8c7e4d73-500e-481e-9f24-bbb640eb2e4b" src="https://github.com/user-attachments/assets/d008cde0-c7bc-4a42-a6c7-0b56f1a9eae8" />


### Relationships and Constraints

<img width="670" height="346" alt="732003202-561a08ad-3cf7-4128-ad8b-63d00ec78f71" src="https://github.com/user-attachments/assets/6da6eb3e-5212-44cb-be6b-5ba89ffa9d79" />

### Assumptions
Each member has a unique MemberID and can join multiple fitness programs.
Each trainer can teach multiple programs and conduct multiple personal training sessions.
Every payment is made by one member and attendance is recorded for every training session.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:

<img width="660" height="459" alt="732004040-d08112e8-5f51-4afc-9f6d-a89904651d9d" src="https://github.com/user-attachments/assets/c289b4e0-d041-4e06-8971-0a6fa6f2fc95" />


### Entities and Attributes

<img width="666" height="398" alt="732004253-cf9d9ce7-9cac-460e-a2e9-723ca78db98a" src="https://github.com/user-attachments/assets/490762b6-2294-46d0-bce5-6bc9f998bff8" />


### Relationships and Constraints

<img width="670" height="288" alt="732004366-1d5c3543-825b-43d7-9379-6cebd8fb729a" src="https://github.com/user-attachments/assets/27488f8a-c451-4ff0-ab53-8202d23f3206" />


### Assumptions
Each member can borrow multiple books, but each loan record belongs to one member and one book.
Every event is conducted in one room and may have one or more speakers.
Overdue fines are applied only when a borrowed book is returned after its due date.
Scenario C: Restaurant Table Reservation &

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:

<img width="664" height="266" alt="732005054-59ff8385-8bdb-4457-a7bf-eac8ad9fa191" src="https://github.com/user-attachments/assets/0a29272a-011c-41df-bef5-2f5328fcc963" />


### Entities and Attributes

<img width="669" height="401" alt="732005187-ee6407b4-db40-4ec9-8254-63f0c10bfa0c" src="https://github.com/user-attachments/assets/f66f5172-52b3-4828-9d40-7ee92c0f5437" />


### Relationships and Constraints

<img width="667" height="358" alt="732005288-7d33ae33-51f0-49c7-a33e-c1c1c8d0a421" src="https://github.com/user-attachments/assets/92f756ef-fd9d-456a-bb75-d38acdbc2d4f" />


### Assumptions
A customer can make multiple reservations, but each reservation belongs to only one customer.
Every reservation is assigned to one table and one waiter.
Each reservation generates one bill, and an order can contain multiple dishes.

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
