```
/usr/java/jdk-14.0.2/bin/java -javaagent:/home/software/JetBrains/Toolbox/apps/IDEA/lib/idea_rt.jar=45569:/home/software/JetBrains/Toolbox/apps/IDEA/bin -Dfile.encoding=UTF-8 -classpath /home/ideajavaprj/hotel_reservation/out/production/hotel_reservation Main

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

4

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

5
Call HotelResource createACustomer
Call AdminResource getCustomer
First Name: fn Last Name: ln Email: n@email.com
Call AdminResource getAllCustomers
First Name: fnl Last Name: lnl Email: l@email.com
First Name: fn Last Name: ln Email: n@email.com
Call AdminResource addRoom
Call HotelResource bookARoom
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
Call HotelResource findARoom
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1002<<<<<<<<<<<
===3 3
===[First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23]
1002
1001
1005
1004
1003
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1002<<<<<<<<<<<
===3 3
===[First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23]
1002
1005
1004
1003
Call AdminResource displayAllReservations
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

2
Room Number: 1005, Price: Free, Room Type: SINGLE
Room Number: 1004, Price: 100.3, Room Type: DOUBLE
Room Number: 1003, Price: 100.3, Room Type: DOUBLE
Room Number: 1002, Price: 50.3, Room Type: SINGLE
Room Number: 1001, Price: 100.3, Room Type: DOUBLE

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

3
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

6

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

2
Enter Email
Format: name@domain.com
l@email.com
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

1
Enter check-in Date
Format: yyyy-MM-dd, example 2031-01-31
2031-03-01
Enter check-out Date
Format: yyyy-MM-dd, example 2031-01-31
2031-03-02
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1002<<<<<<<<<<<
===3 3
===[First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23]
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
Room Number: 1002, Price: 50.3, Room Type: SINGLE
Room Number: 1001, Price: 100.3, Room Type: DOUBLE
Room Number: 1005, Price: Free, Room Type: SINGLE
Room Number: 1004, Price: 100.3, Room Type: DOUBLE
Room Number: 1003, Price: 100.3, Room Type: DOUBLE
<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<
Would you like to book a room? y/n
Please enter y/Y (Yes) or n/N (No)
y
Do you have an account with us? y/n
Please enter y/Y (Yes) or n/N (No)
y
Enter Email
Format: name@domain.com
l@email.com
Which room number would you like to reserve
Four number: 1002
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

4

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

3
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

6

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

2
Enter Email
Format: name@domain.com
l@email.com
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

4

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

3
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

6

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

2
Enter Email
Format: name@domain.com
n@email.com
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

4

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

3
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

4
Enter room number
Four number: 1001
Error Room Exists.
Would you like to add another room y/n
Please enter y/Y (Yes) or n/N (No)
y
Enter room number
Four number: 1008
Enter price per night
9.9
Enter room type: 
1 for single bed, 2 for double bed
1
Would you like to add another room y/n
Please enter y/Y (Yes) or n/N (No)
n

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

6

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

3
Enter Email
Format: name@domain.com
d@e.com
First Name
Only Alphabets, upper case or lower case
afa
Last Name
Only Alphabets, upper case or lower case
ADFd

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

4

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

1
First Name: fnl Last Name: lnl Email: l@email.com
First Name: afa Last Name: ADFd Email: d@e.com
First Name: fn Last Name: ln Email: n@email.com

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

4
Enter room number
Four number: 1008
Error Room Exists.
Would you like to add another room y/n
Please enter y/Y (Yes) or n/N (No)
n

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

2
Room Number: 1008, Price: 9.9, Room Type: SINGLE
Room Number: 1005, Price: Free, Room Type: SINGLE
Room Number: 1004, Price: 100.3, Room Type: DOUBLE
Room Number: 1003, Price: 100.3, Room Type: DOUBLE
Room Number: 1002, Price: 50.3, Room Type: SINGLE
Room Number: 1001, Price: 100.3, Room Type: DOUBLE

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

3
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

6

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

1
Enter check-in Date
Format: yyyy-MM-dd, example 2031-01-31
2031-01-25
Enter check-out Date
Format: yyyy-MM-dd, example 2031-01-31
2031-01-27
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1002<<<<<<<<<<<
>>>>>>>>>>1001<<<<<<<<<<<
>>>>>>>>>>1002<<<<<<<<<<<
===4 4
===[First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26, First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23]
>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
Room Number: 1002, Price: 50.3, Room Type: SINGLE
Room Number: 1008, Price: 9.9, Room Type: SINGLE
Room Number: 1005, Price: Free, Room Type: SINGLE
Room Number: 1004, Price: 100.3, Room Type: DOUBLE
Room Number: 1003, Price: 100.3, Room Type: DOUBLE
<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<
Would you like to book a room? y/n
Please enter y/Y (Yes) or n/N (No)
y
Do you have an account with us? y/n
Please enter y/Y (Yes) or n/N (No)
y
Enter Email
Format: name@domain.com
n@email.com
Which room number would you like to reserve
Four number: 1001



6
7


Wrong RoomNumber, Please Re-select
Four number: Four number: Four number: Four number: Four number: Four number: 
Four number: 1001
Wrong RoomNumber, Please Re-select
Four number: 1008
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1008, Price: 9.9, Room Type: SINGLE from Date: 2031-01-25 to Date: 2031-01-27

Welcome to the Hotel Reservation Application

--------------------------------------------------
1. Find and reserve a room
2. See my reservations
3. Create an account
4. Admin
5. Exit
--------------------------------------------------
Please select a number for the menu option

4

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

3
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-23 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-03-01 to Date: 2031-03-02
First Name: fn Last Name: ln Email: n@email.com reserve Room Number: 1008, Price: 9.9, Room Type: SINGLE from Date: 2031-01-25 to Date: 2031-01-27
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1001, Price: 100.3, Room Type: DOUBLE from Date: 2031-01-24 to Date: 2031-01-26
First Name: fnl Last Name: lnl Email: l@email.com reserve Room Number: 1002, Price: 50.3, Room Type: SINGLE from Date: 2031-01-27 to Date: 2031-02-23

Admin Menu
--------------------------------------------------
1. See all Customers
2. See all Rooms
3. See all Reservations
4. Add a Room
5. Add Test Data
6. Back to Main Menu
--------------------------------------------------
Please select a number for the menu option

```
