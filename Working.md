This is simply a console log of a working `create.sql` and `initialize.sql` files

```
C:\Users\flyfi_000\Documents\School Work\2015 Fall\67-372 Database Systems\term project\372-Final-Project>psql -U postgres -f sql_scripts\create.sql
Password for user postgres:
DROP DATABASE
CREATE DATABASE
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
You are now connected to database "uber" as user "postgres".
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
CREATE TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE
ALTER TABLE

C:\Users\flyfi_000\Documents\School Work\2015 Fall\67-372 Database Systems\term project\372-Final-Project>psql -U postgres -f sql_scripts\initialize.sql
Password for user postgres:
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
You are now connected to database "uber" as user "postgres".
COPY 11
COPY 7
COPY 12
COPY 12
COPY 24

C:\Users\flyfi_000\Documents\School Work\2015 Fall\67-372 Database Systems\term project\372-Final-Project>psql -U postgres -f sql_scripts\show_all.sql
Password for user postgres:
WARNING: Console code page (437) differs from Windows code page (1252)
         8-bit characters might not work correctly. See psql reference
         page "Notes for Windows users" for details.
You are now connected to database "uber" as user "postgres".
 userid | first_name |  last_name  |   picture    |   role
--------+------------+-------------+--------------+----------
      1 | Raja       | Soorimurthi | avatar1.png  | admin
      2 | Joshua     | Hankinson   | avatar2.png  | driver
      3 | Martha     | Twain       | avatar3.png  | driver
      4 | Buzz       | Lightyear   | avatar4.png  | driver
      5 | Monster    | Beefington  | avatar5.png  | driver
      6 | Areolia    | Wu          | avatar6.png  | driver
      7 | Droze      | Mongom      | avatar7.png  | customer
      8 | Frankie    | Talapia     | avatar8.png  | customer
      9 | Nick       | Jankous     | avatar9.png  | customer
     10 | Help       | Me          | avatar10.png | customer
     11 | Bingo      | Town        | avatar11.png | customer
(11 rows)


 carid | userid |     make     |   model    | year | color  | picture  | seats | status
-------+--------+--------------+------------+------+--------+----------+-------+--------
     1 |      2 | Ford         | Mustang    | 1965 | Red    | car1.png |     2 | XL
     2 |      3 | Toyota       | Camry      | 2015 | Grey   | car2.png |     5 | X
     3 |      4 | Buick        | LaCrosse   | 2011 | Beige  | car3.png |     5 | X
     4 |      4 | Lamborghini  | Gallardo   | 2016 | Lime   | car4.png |     2 | XL
     5 |      5 | Honda        | Accord     | 2000 | Blue   | car5.png |     4 | XL
     6 |      6 | Oldsmobile   | Cutlass    | 1980 | Orange | car6.png |     6 | XL
     7 |      6 | Sooriamurthi | Datamobile | 1965 | Brown  | car7.png |    67 | Black
(7 rows)


 credit_cardid | credit_card_number | expiration | cvv2 | userid
---------------+--------------------+------------+------+--------
             1 | 412345678910       | 11/20      | 123  |      7
             2 | 501234567891       | 04/19      | 373  |      8
             3 | 4916971470918662   | 06/12      | 250  |      9
             4 | 4337396688689387   | 10/19      | 272  |     10
             5 | 6011329222534981   | 07/23      | 372  |     11
             6 | 4716109932007129   | 01/16      | 234  |      7
             7 | 4632805614937431   | 05/05      | 467  |      8
             8 | 4539021741702433   | 3/12       | 342  |      9
             9 | 5387885357708094   | 7/17       | 342  |     10
            10 | 6011666446650196   | 8/88       | 345  |     11
            11 | 346056667571769    | 01/14      | 213  |      7
            12 | 373322566295090    | 03/22      | 909  |      8
(12 rows)


 tripid |      trip_timestamp      | duration |        pickup         |      destination       | fare | driverid | credit_cardid
--------+--------------------------+----------+-----------------------+------------------------+------+----------+---------------
      1 | 1:00:00 AM - 02/03/1995  | 20:35    | 1 Infinite Loop       | 5000 Forbes Ave.       | 1324 |        2 |             1
      2 | 12:00:00 PM - 02/05/1995 | 7:44     | 123 Sesame Street     | 7777 Fifth Ave.        | 123  |        2 |             2
      3 | 6:00:00 PM - 02/06/1995  | 35:19    | 1600 Pennsylvania Ave | 9844 Harrison Avenue   | 124  |        2 |             3
      4 | 5:00:00 PM - 02/07/1995  | 22:46    | 9844 Harrison Avenue  | 7789 Olive Street      | 512  |        2 |             4
      5 | 7:00:00 AM - 02/08/1995  | 9:15     | 7789 Olive Street     | 1600 Pennsylvania Ave  | 12   |        3 |             5
      6 | 9:00:00 AM - 02/09/1995  | 7:38     | 7777 Fifth Ave.       | 123 Sesame Street      | 74   |        3 |             6
      7 | 12:30:00 AM - 02/10/1995 | 17:38    | 5000 Forbes Ave.      | 1 Infinite Loop        | 12   |        4 |             7
      8 | 9:00:00 AM - 02/11/1995  | 4:10     | 5560 Forves Ave       | 12 Main Street         | 6    |        4 |             8
      9 | 12:11:00 AM - 02/12/1995 | 3:15     | 1 Hacker Way          | 1313 Mocking Bird Lane | 34   |        4 |             9
     10 | 6:07:06 AM - 02/13/1995  | 23:19    | 122 Yhatzee Road      | 7789 Olive Street      | 87   |        5 |            10
     11 | 12:03:00 AM - 02/14/1995 | 11:11    | 1 Infinite Loop       | 5000 Carillian Point   | 7    |        6 |            11
     12 | 6:00:00 AM - 02/15/1995  | 22:22    | 1600 Pennsylvania Ave | 122 Yhatzee Road       | 324  |        6 |            12
(12 rows)


 ratingid | rating | userid | tripid
----------+--------+--------+--------
        1 |      5 |      2 |      1
        2 |      4 |      7 |      1
        3 |      3 |      2 |      2
        4 |      4 |      8 |      2
        5 |      2 |      2 |      3
        6 |      4 |      9 |      3
        7 |      4 |      2 |      4
        8 |      5 |     10 |      4
        9 |      2 |      3 |      5
       10 |      4 |     11 |      5
       11 |      5 |      3 |      6
       12 |      3 |      7 |      6
       13 |      4 |      4 |      7
       14 |      5 |      8 |      7
       15 |      3 |      4 |      8
       16 |      4 |      9 |      8
       17 |      5 |      4 |      9
       18 |      4 |     10 |      9
       19 |      3 |      5 |     10
       20 |      1 |     11 |     10
       21 |      3 |      6 |     11
       22 |      1 |      7 |     11
       23 |      2 |      6 |     12
       24 |      3 |      8 |     12
(24 rows)
```