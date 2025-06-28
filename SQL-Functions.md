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


****SUM****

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


Quest -  average salary without using Avg functions?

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


SQL> select employee_id, first_name, salary, department_id from employees

 2   where lower(first_name) like 'peter';

EMPLOYEE_ID FIRST_NAME               SALARY DEPARTMENT_ID
----------- -------------------- ---------- -------------
        144 Peter                      2500            50
        150 Peter                     10000            80
        152 Peter                      9000            80



**init function**

Quest - I want initial charachter is capital from JOB_ID?

Select job_id, init(job_id) from employees;


**length function**

Ques - I want to know how many characters in employees first_name?

SQL> select first_name, length(first_name) from employees;

FIRST_NAME           LENGTH(FIRST_NAME)
-------------------- ------------------
Ellen                                 5
Sundar                                6
Mozhe                                 5
David                                 5



**SubString Function**

Ques- I want to know first four characters of employees first_name?

SQL> select first_name, substr(first_name, 1, 4) from employees;

FIRST_NAME           SUBSTR(FIRST_NAM
-------------------- ----------------
Ellen                Elle
Sundar               Sund
Mozhe                Mozh
David                Davi


Quest - I want to know four characters of employees first_name from 2nd position?

SQL> select first_name, substr(first_name, 2, 4) from employees;

FIRST_NAME           SUBSTR(FIRST_NAM
-------------------- ----------------
Ellen                llen
Sundar               unda
Mozhe                ozhe
 

Quest - I want to know last four charachters of employees first_name?

SQL> select first_name, substr(first_name, -4, 4) from employees;

FIRST_NAME           SUBSTR(FIRST_NAM
-------------------- ----------------
Ellen                llen
Sundar               ndar
Mozhe                ozhe


**INSTR Function**

Quest - I want to know where is the e character of employees first_name?

SQL> select first_name, instr(first_name, 'e') from employees;

FIRST_NAME           INSTR(FIRST_NAME,'E')
-------------------- ---------------------
Ellen                                    4
Sundar                                   0
Mozhe                                    5
David                                    0


SQL> select first_name, instr(lower(first_name), 'e') from employees
  2  ;

FIRST_NAME           INSTR(LOWER(FIRST_NAME),'E')
-------------------- ----------------------------
Ellen                                           1
Sundar                                          0
Mozhe                                           5


**distinct function**

quest - duplicate record I want once only?

SQL> select distinct(first_name) from employees;

FIRST_NAME
--------------------
David
Shelli
Amit
Lex

SQL> select count(distinct(first_name))from employees;

COUNT(DISTINCT(FIRST_NAME))
---------------------------
                         91

**Concat function**

Quest- I want single space in first_name and last_name using concat function?

SQL> select concat(first_name, lpad(last_name, length(last_name) + 1)) from employees;

CONCAT(FIRST_NAME,LPAD(LAST_NAME,LENGTH(LAST_NAME)+1))
--------------------------------------------------------------------------------
Ellen Abel
Sundar Ande
Mozhe Atkinson
David Austin
Hermann Baer


SQL> select concat (rpad(first_name, length(first_name) + 1), last_name) from
     employees;

CONCAT(RPAD(FIRST_NAME,LENGTH(FIRST_NAME)+1),LAST_NAME)
--------------------------------------------------------------------------------
Ellen Abel
Sundar Ande
Mozhe Atkinson
David Austin
Hermann Baer

