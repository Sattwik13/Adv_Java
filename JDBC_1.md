## 1. What is JDBC(Java Database Connectivity) ?

- `JDBD` is a java Api which is used to connect java applications with relational databases. By using `JDBC`, a java program can send `SQL queries` to the databases receive results and perform operations like `insert` , `update`, `delete` and `select`.

## 2. Why do we used JDBC ?

- JDBC is  used it to enable communication between java application and databases.
- It allows developer to `store`, `retrieve`, `update` and `delete` data from databases dynamically.

## 3. JDBC Architecture ?

### JDBC Architecture having `4` main components :-
  - `Java Application` which contains business Logic.
  - `JDBC Api` which conatins interfaces and classes.
  - `JDBC Driver` which converts JDBC calls into  specific DB calls.
  - `DATABASE` which is used to store the data.

The java application communiacte with  th Database through JDBC Driver.  

## 4. What are the types of JDBC Driver?

### JDBC have four type of driver :-
  1. `JDBC-ODBC` (It is deprecated for  being slow)
  2. `Native DATABASE Libaries`
  3. `Middlewear Server Libaries`
  4. `Java Driver` (Which directly connects database)

##  5. Why we are using JAVA Driver ?

- Java Driver is platform independent which provides better performance and It doesn't required any external native Libaries. 