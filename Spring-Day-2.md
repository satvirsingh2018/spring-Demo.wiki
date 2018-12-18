# JDBC
JDBC stands for Java Database Connectivity. JDBC is a Java API to connect and execute the query with the database. It is a part of JavaSE (Java Standard Edition). JDBC API uses JDBC drivers to connect with the database.![](https://www.javatpoint.com/images/core/jdbc.png)

**Advantage:**
1. Better performance than all other drivers.
1. No software is required at client side or server side.

**Disadvantage:**
1. Drivers depend on the Database.

## There are 5 steps to connect any java application with the database using JDBC.
1. **Register the Driver class**: The forName() method of Class class is used to register the driver class.
1. **Create connection**: The **getConnection()** method of DriverManager class is used to establish connection with the database.
1. **Create statement**: The createStatement() method of Connection interface is used to create statement. The object of statement is responsible to execute queries with the database.
1. **Execute queries**: The executeQuery() method of Statement interface is used to execute queries to the database. This method returns the object of ResultSet that can be used to get all the records of a table.
1. **Close connection**: By closing connection object statement and ResultSet will be closed automatically. The close() method of Connection interface is used to close the connection.
## Java Database Connectivity with Oracle
1. **Driver class**: The driver class for the oracle database is **com.mysql.cj.jdbc.Driver**
1. **Connection URL**: The connection URL for the MySQL database is **jdbc:mysql://localhost:3306/springDemo** where jdbc is the API, mysql is the database, localhost is the server name on which MySql is running, **3306** is the port number. 
1. **Username**: The default username for the oracle database is system.
1. **Password**: It is the password given by the user at the time of installing the oracle database.
## Operation
1. **Read**: `statement.executeQuery("select * from person");`
1. **Create**: `preparedStatement.executeUpdate()`
1. **Delete**: `statement.executeUpdate("delete from person where id=1");`
## JDBC Template
## ORM
http://hibernate.org/orm/releases/