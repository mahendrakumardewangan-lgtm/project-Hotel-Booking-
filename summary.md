HOTEL ROOM BOOKING SYSTEM – PROJECT SUMMARY

University: Rungta International Skills University
School: School of Computer Science and Engineering
Course: Bachelor of Technology (Computer Science and Engineering)

Student Name: Mahendra Kumar
ERP Number: RU-26-00150
PS No.: 61
Project Title: Hotel Room Booking System
Programming Language: Python 3
File Storage: CSV File Handling

1. Problem Statement

Build a console-based application for a hotel where users can view available rooms, book a room for a guest for a number of nights, cancel a booking and generate a bill.

The booking details are stored in a CSV file named "bookings.csv".

2. Room Details and Billing

Room No.| Room Type| Rate per Night
101| Single| Rs. 2000
102| Double| Rs. 3500
201| Suite| Rs. 6000

Billing Rules:

- Bill = Room Rate × Number of Nights.
- GST = 12%.
- Total Bill = Amount + GST.
- Nights must be between 1 and 30.

3. Concepts Used

- Python Dictionaries
- Python Lists
- Functions
- File Handling
- CSV Module
- Exception Handling
- Conditional Statements
- Loops

4. Approach and Logic

1. Store room details in a dictionary.
2. Store current bookings in a list of dictionaries.
3. Use functions to view available rooms, book rooms, cancel bookings and generate bills.
4. Validate room numbers and number of nights.
5. Prevent double booking of rooms.
6. Use the CSV module to read and write booking records.
7. Load existing bookings from "bookings.csv" when the program starts.
8. Save booking changes to "bookings.csv" after every booking or cancellation.

5. Functions Used

Function| Description
"load_bookings()"| Loads booking records from CSV.
"save_bookings()"| Saves booking records into CSV.
"is_booked()"| Checks room availability.
"find_booking()"| Finds booking details.
"calculate_bill()"| Calculates amount, GST and total.
"print_bill()"| Displays the bill.
"view_available()"| Displays available rooms.
"get_room_number()"| Validates room number.
"book_room()"| Books a room.
"cancel_booking()"| Cancels an existing booking.
"generate_bill()"| Generates the booking bill.
"main()"| Controls the main menu.

6. CSV File Structure

The project stores booking information in "bookings.csv".

The CSV file contains three columns:

- guest
- room
- nights

Example:

guest| room| nights
Amit| 101| 2

The program automatically saves updated booking records in the CSV file.

7. Menu Options

1. View Available Rooms
2. Book a Room
3. Generate Bill
4. Cancel Booking
5. Exit

8. Test Cases and Results

Test Case 1: Normal Input

Input:

- Menu Option 2 (Book)
- Guest: Amit
- Room: 101
- Nights: 2

Expected Output:

Room 101 booked for Amit | 2 nights

Bill: 4000 + GST 480 = Rs. 4480

Actual Output:
<img width="1366" height="768" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/60e90255-dafd-436a-939f-7ff4b3047af7" />

---

Test Case 2: Boundary / Minimum Input

Input:

- Menu Option 2 (Book)
- Guest: Neha
- Room: 102
- Nights: 1 (Minimum)

Expected Output:

Room 102 booked for Neha | 1 night

Bill: 3500 + GST 420 = Rs. 3920

Actual Output:

<img width="1366" height="768" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/9e8afc28-38a4-4d25-8a65-1e8e07d8ddc5" />


---

Test Case 3: Invalid Input

Input:

- Room 101 is already booked by Amit.
- Menu Option 2 (Book)
- Guest: Neha
- Room: 101
- Nights: 3

Expected Output:

Room 101 is already booked. Please choose another room.

Actual Output:

<img width="1366" height="768" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/b4a15d53-4b3a-47de-9968-6ddc70e1866c" />


---

Test Case 4: Different Valid Scenario

Initial CSV Data:

"bookings.csv" contains:

guest| room| nights
Amit| 101| 2

(a) View Available Rooms

Input:

- Menu Option 1 (Available Rooms)

Expected Output:

102 Double Rs. 3500

201 Suite Rs. 6000

Actual Output (a):

<img width="1366" height="768" alt="Screenshot (13)" src="https://github.com/user-attachments/assets/90b7103e-e1ad-47a0-90b1-1fb34aabc7a7" />


(b) Cancel Booking

Input:

- Menu Option 4 (Cancel)
- Room: 101

Expected Output:

Booking for room 101 cancelled. Room 101 is now available.

Actual Output (b):

<img width="1366" height="768" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/97a39fc5-39e2-48fc-a1bc-291432bc4186" />


9. Conclusion

The Hotel Room Booking System successfully manages room availability, bookings, cancellations and bill generation.

The project uses Python dictionaries, lists, functions and CSV file handling to store and manage booking records.

It provides a simple and efficient solution for hotel room booking management.
