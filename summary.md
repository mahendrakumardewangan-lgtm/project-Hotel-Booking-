🏨 HOTEL ROOM BOOKING SYSTEM

Python Based Console Application

A simple and efficient hotel room management system developed using Python. It allows users to manage room availability, bookings, cancellations and bill generation with CSV file storage.

---

👨‍🎓 Student Information

Details| Information
Student Name| Mahendra Kumar
ERP Number| RU-26-00150
PS Number| 61
Course| B.Tech – Computer Science and Engineering
University| Rungta International Skills University

---

📌 1. Project Overview

The Hotel Room Booking System is a console-based Python application designed to simplify hotel room management.

The system provides the following features:

- View available hotel rooms.
- Book rooms for guests.
- Generate booking bills.
- Cancel existing bookings.
- Store booking records permanently using CSV files.

Storage File: "bookings.csv"

🎯 2. Project Objectives

- Develop a simple hotel booking application using Python.
- Manage room availability and booking records.
- Implement booking and cancellation operations.
- Calculate room bills with 12% GST.
- Understand Python functions, dictionaries, lists and file handling.
- Store and retrieve booking information using CSV.

🏢 3. Room Details

Room Number| Room Type| Price / Night
101| Single| Rs. 2,000
102| Double| Rs. 3,500
201| Suite| Rs. 6,000

Billing Calculation

- Room Amount = Room Rate × Number of Nights
- GST = 12% of Room Amount
- Final Bill = Room Amount + GST
- Minimum Stay: 1 Night
- Maximum Stay: 30 Nights

🛠️ 4. Technologies and Concepts Used

Technology / Concept| Purpose
Python 3| Core Programming Language
CSV Module| Reading and Writing Booking Data
Dictionaries| Storing Room Details
Lists| Managing Booking Records
Functions| Dividing the Program into Modules
File Handling| Permanent Data Storage
Exception Handling| Handling Invalid Inputs
Loops and Conditions| Menu and Program Control

⚙️ 5. Working Methodology

The system follows a simple step-by-step process:

1. Room information is stored in a Python dictionary.
2. Booking information is maintained in a list of dictionaries.
3. Existing bookings are loaded from "bookings.csv" when the program starts.
4. Users select an operation from the main menu.
5. The system validates room numbers and the number of nights.
6. Booking availability is checked before confirming a reservation.
7. Bill amount and GST are calculated automatically.
8. Updated booking records are saved to "bookings.csv" after booking or cancellation.

🧩 6. Functions Implemented

Function| Description
"load_bookings()"| Loads existing records from CSV.
"save_bookings()"| Saves booking records into CSV.
"is_booked()"| Checks whether a room is booked.
"find_booking()"| Finds booking details by room number.
"calculate_bill()"| Calculates amount, GST and total bill.
"print_bill()"| Displays the booking bill.
"view_available()"| Displays available hotel rooms.
"get_room_number()"| Validates the room number.
"book_room()"| Handles new room bookings.
"cancel_booking()"| Cancels an existing booking.
"generate_bill()"| Generates a bill for an existing booking.
"main()"| Controls the main program and menu.

💾 7. CSV File Management

The system uses a CSV file named "bookings.csv" to maintain booking records.

CSV Structure

guest| room| nights
Amit| 101| 2
Neha| 102| 1

Example data shown above.

File Operations

- "csv.DictReader()" is used to read booking records.
- "csv.DictWriter()" is used to write booking records.
- "writeheader()" creates the column headings.
- "writerows()" saves multiple booking records.

The booking data remains available when the program is restarted.

🖥️ 8. Main Menu

The application provides five menu options:

===== Hotel Room Booking System =====

1. View available rooms
2. Book a room
3. Generate bill
4. Cancel booking
5. Exit

Enter choice:

---

🧪 9. Test Cases and Results

The following test cases are based on the given project requirements.

Test Case 1 – Normal Input

Input:

- Menu Option: 2 (Book)
- Guest: Amit
- Room: 101
- Nights: 2

Expected Output:

Room 101 booked for Amit | 2 nights
Bill: 4000 + GST 480 = Rs. 4480

Actual Output:

<img width="1366" height="768" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/6504922c-0a84-4eff-a02a-1725d56f6c0f" />


---

Test Case 2 – Boundary / Minimum Input

Input:

- Menu Option: 2 (Book)
- Guest: Neha
- Room: 102
- Nights: 1

Expected Output:

Room 102 booked for Neha | 1 night
Bill: 3500 + GST 420 = Rs. 3920

Actual Output:

<img width="1366" height="768" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/375e675b-ee20-43ac-970b-719995ca7645" />


---

Test Case 3 – Invalid Input

Input:

- Room 101 is already booked by Amit.
- Menu Option: 2 (Book)
- Guest: Neha
- Room: 101
- Nights: 3

Expected Output:

Room 101 is already booked.
Please choose another room.

Actual Output:

<img width="1366" height="768" alt="Screenshot (12)" src="https://github.com/user-attachments/assets/efa11e8a-b30a-4a80-9d53-ed7d230ad53d" />

---

Test Case 4 – Different Valid Scenario

Initial CSV Data:

"bookings.csv"

guest| room| nights
Amit| 101| 2

A. View Available Rooms

Input: Menu Option 1

Expected Output:

Available rooms:

102 Double Rs. 3500
201 Suite Rs. 6000

Actual Output (A):

<img width="1366" height="768" alt="Screenshot (13)" src="https://github.com/user-attachments/assets/3b2feefb-57a5-4fb2-9f31-9519e213e998" />


B. Cancel Booking

Input:

- Menu Option: 4 (Cancel)
- Room: 101

Expected Output:

Booking for room 101 cancelled.
Room 101 is now available.

Actual Output (B):

<img width="1366" height="768" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/68d1fdfa-d5fc-4263-8a90-0ca5939f325d" />


---

▶️ 10. How to Run the Project

Step 1: Open the project folder in Visual Studio Code.

Step 2: Make sure Python 3 is installed.

Step 3: Open the terminal.

Step 4: Execute the following command:

python hotel_booking.py

Step 5: Select the required menu option and use the application.

🏁 11. Conclusion

The Hotel Room Booking System successfully performs basic hotel management operations such as room availability checking, booking, cancellation and bill generation.

This project demonstrates the practical implementation of Python programming concepts and CSV file handling.

It also provides an understanding of how data can be stored, retrieved and updated using file operations.

---

Project: Hotel Room Booking System
Developed By: Mahendra Kumar
PS No.: 61

End of Project Documentation
