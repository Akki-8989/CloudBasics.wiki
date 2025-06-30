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

**to_date function**

SQL> select employee_id, first_name, hire_date from employees where hire_date >       2  to_date('31-12-2006','dd-mm-yyyy');

EMPLOYEE_ID FIRST_NAME           HIRE_DATE
----------- -------------------- ---------
        104 Bruce                21-MAY-07
        107 Diana                07-FEB-07
        113 Luis                 07-DEC-07
        119 Karen                10-AUG-07
        124 Kevin                16-NOV-07



SQL> select employee_id, first_name, salary, hire_date from employees where hire_date > to_date('31-12-2006' , 'dd-mm-yyyy') order by hire_date desc;

EMPLOYEE_ID FIRST_NAME               SALARY HIRE_DATE
----------- -------------------- ---------- ---------
        167 Amit                       6200 21-APR-08
        173 Sundita                    6100 21-APR-08
        166 Sundar                     6400 24-MAR-08
        128 Steven                     2200 08-MAR-08


**extract function**

Quest - I want emoployees hire_date?

SQL> select hire_date, extract(year from hire_date) from employees;

HIRE_DATE EXTRACT(YEARFROMHIRE_DATE)
--------- --------------------------
17-JUN-03                       2003
21-SEP-05                       2005
13-JAN-01                       2001


Quest - how may years work employees?

SQL> select hire_date, extract(year from sysdate) - extract(year from hire_date)      2  from employees;

HIRE_DATE EXTRACT(YEARFROMSYSDATE)-EXTRACT(YEARFROMHIRE_DATE)
--------- ---------------------------------------------------
17-JUN-03                                                  22
21-SEP-05                                                  20
13-JAN-01                                                  24


SQL> select last_day(sysdate) from dual;

LAST_DAY(
---------
30-JUN-25


SQL> select last_day(to_date('6-12-2026', 'dd-mm-yyyy')) from dual;

LAST_DAY(
---------
31-DEC-26


SQL> select add_months (sysdate, 2) from dual;

ADD_MONTH
---------
29-AUG-25

SQL>


SQL> select add_months(to_date('6-12-2026' , 'dd-mm-yyyy'),2) from dual;

ADD_MONTH
---------
06-FEB-27


SQL> select to_char(sysdate, 'day, dd-mm-yyyy') from dual;

TO_CHAR(SYSDATE,'DAY,DD-MM-YYYY')
------------------------------------------------
sunday   , 29-06-2025


SQL> select to_char (add_months(to_date('6-12-2026','dd-mm-yyyy'),2), 'day,dd-mm-yyyy') from dual;

TO_CHAR(ADD_MONTHS(T
--------------------
saturday ,06-02-2027

SQL>


Quest- I want employees who joined after 31-12-2006 and before 01-01-2008?

SQL> select employee_id, first_name, hire_date from employees
  2  Where hire_date > to_date('31-12-2006', 'DD-MM-YYYY') and hire_date < to_date('01-01-2008', 'DD-MM-YYYY');

EMPLOYEE_ID FIRST_NAME           HIRE_DATE
----------- -------------------- ---------
        104 Bruce                21-MAY-07
        107 Diana                07-FEB-07
        113 Luis                 07-DEC-07
        119 Karen                10-AUG-07


Quest- I want employees who joined after 31-12-2006 and before 01-01-2008 using between operator?

SQL> select employee_id, first_name, hire_date from employees
  2  where hire_date between  to_date('31-12-2006', 'DD-MM-YYYY') and  to_date('01-01-2008', 'DD-MM-YYYY');

EMPLOYEE_ID FIRST_NAME           HIRE_DATE
----------- -------------------- ---------
        104 Bruce                21-MAY-07
        107 Diana                07-FEB-07
        113 Luis                 07-DEC-07


Quest - I want the total salry of employees with comission_pct added?

Note - nvl(commission_pct,0) use for the convert null value to 0.

SQL> select employee_id, first_name, salary, nvl(commission_pct,0), salary + (salary +  nvl(commission_pct,0)) "Total Salary" from employees;

EMPLOYEE_ID FIRST_NAME               SALARY NVL(COMMISSION_PCT,0) Total Salary
----------- -------------------- ---------- --------------------- ------------
        100 Steven                    24000                     0        48000
        101 Neena                     17000                     0        34000
        102 Lex                       17000                     0        34000
        103 Alexander                  9000                     0        18000
        104 Bruce                      6000                     0        12000


**Group by clause**

Quest - How many Employees work in Departments?

SQL> select department_id, count(*) from employees group by department_id;

DEPARTMENT_ID   COUNT(*)
------------- ----------
           50         45
           40          1
          110          2
           90          3
           30          6
           70          1
                       1
           10          1


SQL> select department_id, count(*) from employees where department_id !=50 group by department_id;

DEPARTMENT_ID   COUNT(*)
------------- ----------
           10          1
           20          2
           30          6
           40          1


**Having Clause**

SQL> select department_id, count(*) from employees group by department_id  having count(*) > 5;

DEPARTMENT_ID   COUNT(*)
------------- ----------
           50         45
           30          6
          100          6
           80         34

Quast - fine duplicate first_name?
SQL> select first_name, count(*) from employees group by  first_name having count(*) > 1;

FIRST_NAME             COUNT(*)
-------------------- ----------
David                         3
Alexander                     2
Randall                       2


**Systax  structure- **

SQL> select <field name> from <table/view name> where <condition> group by field name having condition order by field name;


