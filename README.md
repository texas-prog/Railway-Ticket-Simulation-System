# Railway Ticket Reservation System

A Python and SQLite-based **command-line railway ticket reservation
simulator**. This project demonstrates how a reservation workflow can be
implemented using object-oriented programming, relational database
design, SQL queries, and basic booking logic.

> **Disclaimer:** This is an educational simulation. It is not connected
> to Indian Railways or IRCTC and does not implement official train
> schedules, reservation quotas, RAC, fares, or cancellation/refund
> rules. Do not use it to make real travel bookings.

## Features

-   **Train search:** Search active trains between source and
    destination station codes.
-   **Seat availability:** View class-wise capacity, confirmed bookings,
    available seats, and waitlisted bookings.
-   **Ticket booking:** Book for up to six passengers in one booking.
-   **Seat allocation:** Assign a coach and seat number when sufficient
    capacity is available.
-   **Waitlist simulation:** Add bookings to a waitlist when the
    selected class does not have enough available seats.
-   **PNR generation:** Generate a unique, simulation PNR for each
    booking.
-   **Ticket retrieval:** Display booking and passenger details using
    the PNR.
-   **Cancellation:** Cancel a booking and calculate a simulated refund.
-   **Waitlist promotion:** Attempt to confirm waitlisted bookings when
    seats become available.
-   **Admin operations:** Add stations, trains, route stops, and
    coaches; deactivate trains.
-   **System report:** Display counts of stations, trains, bookings,
    passengers, booking statuses, and active booking value.
-   **Demo data:** Automatically populate sample stations, trains,
    routes, coaches, and fares when the corresponding tables are empty.

## Technology Stack

  Technology                Purpose
  ------------------------- ---------------------------------------------------
  Python 3.9+               Application logic and command-line interface
  SQLite                    Local relational database
  `sqlite3`                 Python database interface
  `dataclasses`             Structured passenger and search-result objects
  `datetime`                Date validation, timestamps, and journey duration
  Python standard library   Random PNR suffix and input utilities

No third-party Python packages are required.

## Project Structure

``` text
railway-ticket-reservation-system/
│
├── railway_ticket_system.py   # Main application source code
├── railway.db                 # SQLite database (created on first run)
└── README.md                  # Project documentation
```

The database file is generated automatically in the current working
directory when the application runs. It does not need to be created
manually.

## Getting Started

### 1. Clone the repository

``` bash
git clone https://github.com/<your-username>/<your-repository-name>.git
cd <your-repository-name>
```

Replace the URL placeholders with your GitHub username and repository
name.

### 2. Check Python installation

Python 3.9 or newer is recommended.

``` bash
python --version
```

On some systems, use `python3` instead of `python`.

### 3. Run the application

``` bash
python railway_ticket_system.py
```

On systems where the Python command is `python3`:

``` bash
python3 railway_ticket_system.py
```

On first execution, the application creates the SQLite tables and seeds
demonstration data. It then displays the interactive menu.

## Main Menu

The application provides the following options:

    Option Operation
  -------- ---------------------------------
         1 Search trains
         2 Check seat availability
         3 Book ticket
         4 Print ticket / check PNR status
         5 Cancel ticket
         6 List stations
         7 List trains
         8 View system report
         9 Admin: add station
        10 Admin: add train
        11 Admin: add route stop
        12 Admin: add coach
        13 Admin: deactivate train
         0 Exit

Follow the prompts shown in the terminal to complete each operation.

## Demo Data

The source code includes illustrative sample records.

### Sample stations

  Code   Station
  ------ --------------------
  NDLS   New Delhi
  GZB    Ghaziabad
  CNB    Kanpur Central
  LKO    Lucknow
  ALD    Prayagraj Junction
  BSB    Varanasi Junction
  JHS    Jhansi Junction
  BPL    Bhopal Junction
  AGC    Agra Cantt

### Sample trains

  Train number   Train name
  -------------- ---------------------------------
  12001          Shatabdi Simulation Express
  12555          Gomti Simulation Express
  12192          Delhi-Bhopal Simulation Express
  22416          Kashi Simulation Express

These names and route details are sample data for demonstrating the
program, not official railway timetable information.

### Supported travel classes

  Code   Class
  ------ -----------
  SL     Sleeper
  3A     AC 3-Tier
  2A     AC 2-Tier
  1A     First AC
  CC     Chair Car

## Database Design

The SQLite database contains the following main tables:

  -----------------------------------------------------------------------
  Table                               Description
  ----------------------------------- -----------------------------------
  `stations`                          Station codes, names, and cities

  `trains`                            Train numbers, names, types, and
                                      active status

  `routes`                            Train stops, stop order,
                                      arrival/departure times, and
                                      distance

  `coaches`                           Coach codes, class codes, and seat
                                      capacities

  `fares`                             Base fare and per-kilometre rate by
                                      train and class

  `bookings`                          PNR, journey, route, class, status,
                                      fare, and booking timestamp

  `passengers`                        Passenger details and seat
                                      allocation information

  `waitlist`                          Waitlist booking references and
                                      queue positions
  -----------------------------------------------------------------------

Foreign-key relationships connect the route, coach, fare, booking,
passenger, and waitlist records to their parent records.

## How the Booking Workflow Works

1.  The user selects a train, journey date, source, destination, and
    class.
2.  The application validates the date, route, class, and passenger
    count.
3.  The fare is calculated using the configured route distance, class
    rate, class multiplier, base fare, and simulated charges.
4.  The system checks the selected class's capacity for the journey
    date.
5.  If enough seats are available, the booking is marked `CONFIRMED` and
    seats are assigned.
6.  If there are not enough seats, the booking is intended to be marked
    `WAITLIST`.
7.  A PNR is generated and can be used to retrieve the ticket.
8.  On cancellation, a simulated refund is calculated and the system
    attempts to promote waitlisted bookings.

## Important Notes and Known Limitations

This repository represents a learning project, not a production
reservation platform.

-   **Waitlist booking issue:** In the current source, the waitlist
    branch of `book_ticket()` contains a query that references
    `journey_date` in the `waitlist` table. That column does not exist
    in the schema. As a result, attempting a waitlist booking can raise
    an SQLite `OperationalError`. The unused query should be removed;
    the following query already calculates the position by joining
    `waitlist` with `bookings`.
-   **Transaction handling:** Database writes are committed individually
    by the `Database.execute()` helper. A failure partway through a
    multi-step booking or cancellation can therefore leave partially
    updated data. A transaction should cover each complete logical
    operation.
-   **Schedule limitation:** Train search validates the date format, but
    does not filter by operating days or a date-specific timetable.
-   **Berth preferences:** Preferences are collected and stored, but the
    current seat allocator does not use them to choose seats.
-   **RAC:** The application has confirmed and waitlist states; it does
    not implement an actual RAC allocation process.
-   **Security:** There is no user login, administrator authentication,
    or role-based access control.
-   **Concurrency:** The program does not implement production-grade
    concurrent booking protection.
-   **Fare and refund rules:** All fare components and refund
    percentages are simulated and are not official railway rules.
-   **No live integration:** The application does not connect to IRCTC,
    railway APIs, payment gateways, or live train data.

## Possible Future Improvements

-   Fix and test the waitlist booking flow.
-   Add transaction boundaries and rollback handling for booking and
    cancellation.
-   Add automated unit and integration tests.
-   Introduce date-specific train schedules and operating-day
    validation.
-   Improve seat allocation and apply berth preferences.
-   Add authentication and administrator roles.
-   Add concurrency-safe seat allocation.
-   Build a graphical or web-based user interface.
-   Add booking history, notifications, and payment simulation.
-   Improve input validation and reporting.

## Contributing

Contributions and suggestions are welcome.

1.  Fork the repository.

2.  Create a feature branch:

    ``` bash
    git checkout -b feature/your-feature
    ```

3.  Commit your changes:

    ``` bash
    git commit -m "Add your feature"
    ```

4.  Push the branch and open a Pull Request.

For bug reports, include the steps to reproduce the issue and the
relevant error message.

## License

No license has been specified for this project yet. If you plan to
publish the repository for reuse, choose and add an appropriate
open-source license file (for example, MIT) after confirming that you
have the rights to license all included material.

## Author

**Project:** Railway Ticket Reservation System\
**Language:** Python\
**Database:** SQLite\
**Type:** Educational / Academic Project
