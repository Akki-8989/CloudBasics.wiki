# SQL DAY 1

-- **RDBMS** -  Relational Database Management System

--Structural Database -  
Column = Fields 
Row - Record 

**-- CORDBS Rules**

--**ACID** - 
1. A – Atomicity
Definition: A transaction is all or nothing. It must either be fully completed or not executed at all.

Example: If a bank transfer involves debiting one account and crediting another, both steps must succeed. If one fails, the entire transaction is rolled back.

2. C – Consistency
Definition: A transaction must take the database from one valid state to another valid state, maintaining database rules and constraints.

Example: If there's a rule that an account balance cannot be negative, a transaction violating this rule will not be allowed.

3. I – Isolation
Definition: Transactions are independent of each other. The outcome should be the same whether transactions run concurrently or sequentially.

Example: Two users transferring money at the same time should not interfere with each other’s data.

4. D – Durability
Definition: Once a transaction is committed, it remains so, even in case of a system crash.

Example: After you receive a confirmation of a successful bank transfer, the change is permanent—even if the power goes out right after.

** SQL PLUS** -
 Sql Plus is the tool of Interact to the database.

 ## SQL Types (Categories)
SQL is divided into different types based on their functionality. Here are the main categories:

**1. DDL – Data Definition Language**

Used to define and manage database structure (schema).

CREATE – Creates a new table, database, index, etc.

ALTER – Modifies an existing database object.

DROP – Deletes objects like tables or databases.

TRUNCATE – Removes all records from a table (faster than DELETE).

**2. DML – Data Manipulation Language**

Used to manage data within tables.

SELECT – Retrieves data.

INSERT – Adds new data.

UPDATE – Modifies existing data.

DELETE – Removes data.

**3. DCL – Data Control Language**

Used to control access and permissions.

GRANT – Gives user access privileges.

REVOKE – Removes user access privileges.

**4. TCL – Transaction Control Language**

Used to manage transactions in the database.

COMMIT – Saves all changes.

ROLLBACK – Undoes changes since the last commit.

SAVEPOINT – Sets a save point within a transaction.

SET TRANSACTION – Defines transaction characteristics.

**5. DQL – Data Query Language**

Used to query data.

SELECT – (Also part of DML) but often treated as DQL for querying purposes.



****To  connect Sql with putty
IP Address - 45.123.110.70
user Id : oracle
password : oracle@91


Connect to the Server

1) **-- LogIn **
Id - oracle 
Password - oracle@91
![Screenshot 2025-06-22 152633](https://github.com/user-attachments/assets/97ffd67d-71b4-481a-af6b-0df6f22dea36)

2) How to Know how many database is created on Server?
command - cat /etc/oratab

![Screenshot 2025-06-22 153434](https://github.com/user-attachments/assets/a0cf9afb-a431-4f70-9736-68d776f00da7)

3) How to Know Which Database is Running?
command - ps -ef | grep pmon
![Screenshot 2025-06-22 153931](https://github.com/user-attachments/assets/f3e2223f-dede-4b25-900a-bcee7e31a7a9)

4) how to set the Environment?
command - . oraenv  ---to set Environment
command - prod     ---to set database

![Screenshot 2025-06-22 154338](https://github.com/user-attachments/assets/ddf31d38-72d5-4d95-b500-91a869432ca9)

5) how to log in on Database?
command - sqlplus hr    ----hr is the user
command - oracle        ----oracle is the password
OR 
command - sqlplus hr/oracle

![Screenshot 2025-06-22 160337](https://github.com/user-attachments/assets/a1e12da9-3a16-4f5e-aa4c-a1892c5e401e)

6) to Know which user is logged in 
command - show user
![Screenshot 2025-06-22 160927](https://github.com/user-attachments/assets/455f5cf4-a66f-4aa4-9e0d-f17dda17bc36)

7) to know haw many of object in Database?
command - select * from tab;
![Screenshot 2025-06-22 161357](https://github.com/user-attachments/assets/19b13963-72fd-4d62-9eba-95462e71edc4)

8) Reduce the Size of field format 
command - col tname format a20 
![Screenshot 2025-06-22 161647](https://github.com/user-attachments/assets/dadf70ec-0690-435a-b2d0-f0697e2c43fe)

9) to know how many fields in table 
command - desc employees
![Screenshot 2025-06-22 161912](https://github.com/user-attachments/assets/df245583-97a4-4751-a00d-9467a9c7466a)

## SQl Assignment 1
[SQL Assignment_1_SHA.docx](https://github.com/user-attachments/files/20852782/SQL.Assignment_1_SHA.docx)
