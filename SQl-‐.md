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

# SQL PLUS - Sql Plus is the tool of Interact to the database.

****To  connect Sql with putty
IP Address - 45.123.110.70
user Id : oracle
password : oracle@91

