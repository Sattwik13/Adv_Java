## 1. What is JDBC(Java Database Connectivity) ?

- `JDBD` is a java Api which is used to connect java applications with relational databases. By using `JDBC`, a java program can send `SQL queries` to the databases receive results and perform operations like `insert` , `update`, `delete` and `select`.

## 2. Why do we used JDBC ?

- JDBC is  used it to enable communication between java application and databases.
- It allows developer to `store`, `retrieve`, `update` and `delete` data from databases dynamically.

## 3. JDBC Architecture ?

### JDBC Architecture having `4` main components :-
  - `Java Application` <I>which contains business Logic.</I>
  - `JDBC Api` <I>which contains interfaces and classes.</I>
  - `JDBC Driver` <I>which converts JDBC calls into  specific DB calls.</I>
  - `DATABASE`<I> which is used to store the data.</I>

The java application communiacte with the Database through JDBC Driver.  

## 4. What are the types of JDBC Driver?

### JDBC have four type of driver :-
  1. `JDBC-ODBC` (It is deprecated for  being slow)
  2. `Native DATABASE Libaries`
  3. `Middlewear Server Libaries`
  4. `Java Driver` (Which directly connects database)

##  5. Why we are using JAVA Driver ?

- Java Driver is platform independent which provides better performance and It doesn't required any external native Libaries. 

## 6. What is Driver Manager ?

- Driver Manager is a class, that manages `JDBC` driver.
- It establishes the connection between Java Application and Database.

## 7. What is connection ?

- Connection represents an active session between java `Application` and `Database`.
- It allows SQL statements to be executed.

## 8. What is Statement ? 

- Statement is used it to execute static SQL queries without parameters.
- It is simple to use but, less secure and slow-over compare to prepared statement.

## 9. What is prepared Statement?

- prepared Statement is a sub interface of statement interface, which is used it to execute `parameterized SQL` queries. 
- It improves performance and enhance the security.

## 10. DIFF between statement and prepared Statement ?

| <B>Statement</B> | <B>Prepared Statement</B> |
| ---------------------- | ---------------- |
|  Statement execute SQL queries directly. and It will compile the query everytime.| prepared Statement is precompiled and faster and more secured.
|  It will make performance slow. | It will not compile the queries everytime. It complie only one Time. |