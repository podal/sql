# Docker Help for podal/sql

There are three different Docker images depending on how you want to use io.github.podal:sql.

## Images

### podal/sql

Contains Java and the io.github.podal:sql library.

Useful when you want to:
* run Java programs
* test SQL quickly
* use JDBC drivers directly inside the container


### podal/sql-jshell
Contains Java, io.github.podal:sql, and JShell.

Useful when you want to:
* test code interactively
* experiment with SQL
* execute commands line by line

### podal/sql-pipe
Allows Java code to be piped directly into Docker.

Useful when you want to:
* run small scripts quickly
* use shell pipelines
* automate SQL/Java tasks from the terminal
* Database Variants

## Available tags:


            tag1: "podal/sql:all-"
            tag1: "podal/sql:mariadb-"
            tag1: "podal/sql:mysql-"
            tag1: "podal/sql:oracle-"
            tag1: "podal/sql:postgres-"
            tag1: "podal/sql:sqlite-"


| tag      | Content                                   | Example                  |
|----------|-------------------------------------------|--------------------------|
| mariadb  | MariaDB only                              | podal/sql:mariadb-1.0.1  |
| mysql    | MySQL only                                | podal/sql:mysql-1.0.1    |
| postgres | PostgreSQL only                           | podal/sql:postgres-1.0.1 |
| oracle   | Oracle only                               | podal/sql:oracle-1.0.1   |
| litesql  | SQLite only                               | podal/sql:postgres-1.0.1 |
| all      | all the abovedatabase drivers             | podal/sql:all-1.0.1      |
| none     | only the classes without database drivers | podal/sql:1.0.1          |

## Example:
```
docker run -i podal/sql:all-1.0.1
```


## Example: Using JShell
Start JShell:
```
docker run -it podal/sql-jshell:all-1.0.1
```

### Example session:
```
jshell> import sql.SQL;
jshell> record Info(int nr){}
jshell> SQL.connect("jdbc:sqlite:db");
jshell> SQL.list(Info.class, "select 1 as nr");
jshell> /exit
```

## Example: Piping Java Code
You can execute Java code directly through standard input.
''''
echo 'void main() {
  sql.SQL.connect("jdbc:sqlite:db");
  sql.SQL.list("select 1").forEach(a -> IO.println(a));}
' | docker run -i podal/sql-pipe:all-1.0.1

 Output:
```
[1]
```
### Common Use Cases
Quick SQL testing:
```
docker run -it podal/sql-jshell:litesql-1.0.1
```
### Running scripts in CI/CD:
```
cat script.java | docker run -i podal/sql-pipe:postgres-1.0.1
```

### Java with JDBC drivers included:
```
docker run -it podal/sql:mysql-1.0.1
```
#### Tips
* Use -it for interactive sessions
* Use -i when piping data into the container
* SQLite works immediately without an external database
* For MySQL/PostgreSQL/MariaDB, provide a proper JDBC URL

## Example:
SQL.connect("jdbc:postgresql://host/db?user=user&password=password");