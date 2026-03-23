# Final Project - Hotel Reservation System

## Client Request

> Hello,
>
> I am the owner of a small hotel in Savonlinna. My hotel has 20 rooms of four different types: single rooms, double rooms, suites, and deluxe rooms. Currently I handle all reservations on paper and Excel spreadsheets, but this has become impossible - reservations overlap, customer information gets lost, and I cannot track revenue or occupancy in any meaningful way.
>
> I need a command-line based reservation system that I can use to manage the hotel's daily operations. No graphical interface is needed - I want a simple and reliable tool.
>
> **What the system must do:**
>
> **Room management:**
>
> - View all rooms and their details (number, type, price/night, floor, description, maximum capacity)
> - Search for available rooms for a given date range
> - Be able to filter rooms by type
>
> **Customer management:**
>
> - Register new customers (first name, last name, email, phone number)
> - Search for customers by name or email
> - View a customer's reservation history
>
> **Reservation management:**
>
> - Make a reservation for a specific customer and room for a selected date range
> - The system must automatically calculate the total price (nights × price/night)
> - Prevent overlapping reservations - the same room cannot be booked for two customers at the same time
> - Cancel a reservation
> - View all active reservations
> - View a specific customer's reservations
>
> **Statistics:**
>
> - Occupancy rate for a given date range (how many rooms are booked vs. total rooms)
> - Total revenue for a given date range
> - Number of reservations for a given date range
>
> **Data storage:**
>
> - All data (rooms, customers, reservations) must be stored persistently so that it survives program restarts
> - I want the data to be saved to JSON files, so I can inspect them manually if needed
>
> **Room types and prices:**
>
> | Type   | Price/night | Max. capacity |
> | ------ | ----------- | ------------- |
> | Single | €89         | 1             |
> | Double | €129        | 2             |
> | Suite  | €199        | 3             |
> | Deluxe | €289        | 4             |
>
> **Hotel rooms:**
>
> My hotel has 20 rooms:
>
> - Rooms 101-105: Single (1st floor)
> - Rooms 201-205: Double (2nd floor)
> - Rooms 301-305: Suite (3rd floor)
> - Rooms 401-405: Deluxe (4th floor)
>
> Each room's description can be simple, e.g. "Cozy single room" or similar.
>
> The program must be reliable. If I try to do something wrong (for example, book an already booked room or enter an empty name), the system must report the error clearly and not crash.
>
> Thank you,
> Matti Hotellinen
> Hotel Saimaa, Savonlinna

---

## Assignment

This is the course's final project. Your task is to implement the reservation system requested by the client as a C# console application.

Everything is yours to design and implement: the user interface, classes, interfaces, services, business logic, data storage, and unit tests.

---

## Grading Criteria

### Pass

- The program starts and the CLI works with basic functionality
- Model classes are implemented
- Reservation creation and cancellation work
- Overlapping reservations are prevented
- Data is saved to JSON files and loaded on startup

### Good

- All client-requested features are implemented
- Search and filter functions work
- Statistics (occupancy rate, revenue, reservation count) work
- Interfaces and dependency injection are used
- At least 15 unit tests that test business logic
- Input validation is implemented (empty fields, invalid dates, etc.)

### Excellent

- Clean and well-thought-out architecture (clear separation of responsibilities between classes)
- Comprehensive error handling and validation in all services
- At least 25 unit tests, dependencies mocked
- Code is well-named, readable, and maintainable
- Async/await used consistently in operations where it makes sense
- Program usage is smooth and error messages are clear

---

## Submission

Submit the work to a GitHub repository and present your work to me in class, where I will ultimately perform the assessment

> [!IMPORTANT]
> The presentation is mandatory in order to receive grade for the Final Project. If no presentation is given the project grade will be marked 0/failed.
