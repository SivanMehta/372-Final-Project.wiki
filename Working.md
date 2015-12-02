This is simply a console log of a working test, which is just basically just running `test/test.sql` with crashing with no errors

```
$ psql -U postgres -f test/test.sql | grep ERROR
```

If all is working, you will simply see **no output**, otherwise the errors will be produced. If you choose to leave off the `| grep ERROR`, you will see more verbose output detailing each step of the test

```
$ psql -U postgres -f test/test.sql
psql (9.4.1, server 9.4.4)
You are now connected to database "postgres" as user "postgres".
DROP DATABASE
CREATE DATABASE
psql (9.4.1, server 9.4.4)
You are now connected to database "uber" as user "postgres".
CREATE FUNCTION
CREATE FUNCTION
CREATE FUNCTION
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
psql (9.4.1, server 9.4.4)
You are now connected to database "uber" as user "postgres".
COPY 11
COPY 5
COPY 12
COPY 12
COPY 24
CREATE FUNCTION
CREATE TRIGGER
INSERT 0 1
```