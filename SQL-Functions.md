**Count Function -**
SQL> select count(employee_id) from employees;

COUNT(EMPLOYEE_ID)
------------------
               107

SQL> select count (commission_pct) from employees;

COUNT(COMMISSION_PCT)
---------------------
                   35

SQL> select count(*) from employees;

  COUNT(*)
----------
       107

**SUM**
Ques - I want sum of the sallaries of all the Employees?
SQL> select sum(salary) from Employees
  2  ;

SUM(SALARY)
-----------
     691416

**Average**
Ques - I want the average salary of all the employees?

 Select Avg(salary) from Employees;

AVG(SALARY)
-----------
 6461.83178

-- average salary without using Avg functions?

SQL> select sum(salary)/count(salary) from employees;

SUM(SALARY)/COUNT(SALARY)
-------------------------
               6461.83178

**round**
-- suppose I want average salary in last only get two decimal?
SQL> select round(avg(salary),2) from employees;

ROUND(AVG(SALARY),2)
--------------------
             6461.83

**max/min functions**
SQL> select max(salary) from employees;

MAX(SALARY)
-----------
      24000


SQL> select min(salary) from employees;

MIN(SALARY)
-----------
       2100

**Single Row return Function **

SQL> select count(*), sum(salary), avg(salary), max(salary), min(salary) from employees;

  COUNT(*) SUM(SALARY) AVG(SALARY) MAX(SALARY) MIN(SALARY)
---------- ----------- ----------- ----------- -----------
       107      691416  6461.83178       24000        2100

**Upper/Lower functions** 
Ques - I want first name in Capital letters?
SQL> select first_name, upper(first_name) from employees;

FIRST_NAME           UPPER(FIRST_NAME)
-------------------- --------------------
Ellen                ELLEN
Sundar               SUNDAR
Mozhe                MOZHE

SQL> select first_name, lower(first_name) from employees;

FIRST_NAME           LOWER(FIRST_NAME)
-------------------- --------------------
Ellen                ellen
Sundar               sundar
Mozhe                mozhe
David                david
Hermann              hermann
Shelli               shelli
Amit                 amit
Elizabeth            elizabeth
Sarah                sarah
David                david
Laura                laura
