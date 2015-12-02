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
psql (9.4.1, server 9.4.4)
You are now connected to database "uber" as user "skmehta".
Community Admin
Get average rating for each driver
        name        | rating
--------------------+--------
 Areolia Wu         |   2.50
 Joshua Hankinson   |   3.50
 Buzz Lightyear     |   4.00
 Martha Twain       |   3.50
 Monster Beefington |   3.00
(5 rows)

Get average rating for each customer
      name       | rating
-----------------+--------
 Bingo Town      |   2.50
 Droze Mongom    |   2.67
 Frankie Talapia |   4.00
 Nick Jankous    |   4.00
 Help Me         |   4.50
(5 rows)

Show customer #8’s credit cards
 Last four digits |  Exp
------------------+-------
 3333             | 04/19
 7431             | 05/05
 5090             | 03/22
(3 rows)

See all drivers
  Name   | picture  |     Make     |   Model    | Year | Color | picture  | Seats | Tier
---------+----------+--------------+------------+------+-------+----------+-------+------
 Joshua  | car1.png | Ford         | Mustang    | 1965 | Red   | car1.png |     2 | XL
 Martha  | car2.png | Toyota       | Camry      | 2015 | Grey  | car2.png |     5 | X
 Buzz    | car3.png | Buick        | LaCrosse   | 2011 | Beige | car3.png |     5 | X
 Monster | car4.png | Lamborghini  | Gallardo   | 2016 | Lime  | car4.png |     2 | XL
 Areolia | car5.png | Sooriamurthi | Datamobile | 2000 | Blue  | car5.png |     4 | XL
(5 rows)

Driver
get a ride destination
   destination
-----------------
 7777 Fifth Ave.
(1 row)

get pickup destination
      pickup
-------------------
 123 Sesame Street
(1 row)

Receive payment
UPDATE 1
UPDATE 1
Update my car
UPDATE 1
see a customer rating
 first_name | last_name |        avg
------------+-----------+--------------------
 Martha     | Twain     | 3.5000000000000000
(1 row)

Customer
indicate my location and destination
INSERT 0 1
see all the drivers
        name        |   picture
--------------------+-------------
 Joshua Hankinson   | avatar2.png
 Martha Twain       | avatar3.png
 Buzz Lightyear     | avatar4.png
 Monster Beefington | avatar5.png
 Areolia Wu         | avatar6.png
(5 rows)

create a new credit card
INSERT 0 1
```