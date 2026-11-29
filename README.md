# SlotFinder: Simple Calendar & Booking System (Console Version)

**OOP 101 - Object-Oriented Programming | Group 10 | BSIT 2109**
Batangas State University - The National Engineering University, Alangilan Campus
College of Informatics and Computing Sciences | 1st Semester, AY 2026-2027

---

## 1. Project Title

**SlotFinder: Simple Calendar & Booking System**

## 2. Project Description

SlotFinder is a console (text-menu) Java application for opening, viewing, booking and cancelling time slots. A service provider lists the times they are available, and clients choose an open time and book it. Each slot can only be booked once, so two people can never hold the same time. Every question in the program repeats until a valid answer is given, so a typing mistake never crashes it.

## 3. Problem Being Addressed

Manual appointment scheduling often causes accidental double-bookings, miscommunication between clients and service providers, poor schedule visibility and delayed confirmations. There is no simple, error-free system for opening, viewing, reserving and managing time-bound service slots without scheduling conflicts. This affects small business managers, tutors, freelancers, service providers and their clients.

## 4. Project Objectives

**General objective:** To develop a functional, robust Java-based application that automates time-slot management, calendar scheduling and appointment bookings using core Object-Oriented Programming principles.

**Specific objectives:**
- Implement interactive slot creation, listing, reservation and cancellation workflows.
- Incorporate automated conflict-detection logic that prevents double-booking of any time slot.
- Validate all user date and time inputs and handle operational exceptions gracefully.
- Demonstrate the four core OOP principles (Abstraction, Encapsulation, Inheritance, Polymorphism) in the software architecture.

## 5. Target Users

| Target user | How they use the system |
|---|---|
| Administrator / Service Provider | Adds and removes time slots, reviews all bookings, and cancels bookings when necessary |
| Client / Customer | Browses and filters open times, books a time, and views or cancels their own bookings |

## 6. Main Features

| Feature | Description |
|---|---|
| Week at a glance | A calendar table of dates and times showing which slots are open or full |
| Find and book a time | Browse by day, service, time range, or all open times, then book by typing a number and entering a name and email. A receipt is shown after booking |
| Conflict detection | A booked slot cannot be booked again, and two slots cannot share the same date and time |
| Service types and pricing | Standard, Priority and Consultation slots. Priority slots add a priority fee to the base price |
| My bookings | Clients enter their email to see their bookings and cancel one. A cancelled slot opens again |
| Admin tools | Add slots, remove slots, see all bookings and cancel bookings, protected by an admin key |
| Input validation | Checks the date (YYYY-MM-DD), time (HH:mm), email format and prices, and asks again if they are wrong |

## 7. Technologies Used

- **Java 17 or newer** (JDK), with no external libraries or build tools
- **Visual Studio Code** with the Extension Pack for Java
- **GitHub**, with GitHub Actions (compile check) and Codespaces

## 8. Team Members and Roles

| Member | SR-Code | Role |
|---|---|---|
| Advincula, Vreanna | 25-01149 | Documentation |
| Anonuevo, Kian Zyrel | 25-07195 | Lead Programmer |
| Banaag, Rainier M. | 25-01377 | Project Leader |
| Famisaran, John Steven | 25-08908 | System / Design Lead |

## 9. OOP Concepts Demonstrated

SlotFinder uses the four main OOP pillars (Encapsulation, Inheritance, Polymorphism and Abstraction) and four supporting concepts (Classes and Objects, Methods, Exception Handling and Collections). Each one is explained below with where it appears in the code and how it is used.

### Encapsulation

**What it means:** keeping data private and allowing it to change only through methods that check the value first.

**Where:** `Slot`, `User`, `Appointment`, `BookingService`

**How it is used:** the `isBooked` field in `Slot` is private. The only way to book a slot is `reserve()`, which refuses a slot that is already taken. This is what prevents double-booking.

```java
private boolean isBooked;

public void reserve() throws SlotUnavailableException {
    if (isBooked) throw new SlotUnavailableException("That slot was just booked. Pick another open time.");
    isBooked = true;
}
```

Other examples: `User.setEmail()` rejects an invalid email, `Slot.setBasePrice()` rejects a negative price, an `Appointment` status changes only through `confirm()` and `cancel()`, and the lists inside `BookingService` are private, so other classes can only use its public methods.

**Benefit:** data can never be put into an invalid state by accident.

### Inheritance

**What it means:** a child class reuses everything from a parent class and adds only what is different.

**Where:**
- `Client` and `Admin` extend `User`
- `StandardSlot` and `VipSlot` extend `Slot`
- `Slot` and `Appointment` extend `BookingEntity`
- `SlotUnavailableException`, `InvalidTimeFormatException` and `BookingNotFoundException` extend `Exception`

**How it is used:** every user needs a name, an email and an ID, so that code is written once in `User`. `Client` and `Admin` inherit it and call `super(...)` to pass their values up.

```java
public class Client extends User {
    public Client(String userId, String name, String email) { super(userId, name, email); }
}
```

`StandardSlot` and `VipSlot` get the date, time, `reserve()` and `release()` from `Slot`, and add only their own details, such as `priorityFee`.

**Benefit:** less repeated code, and a change in the parent applies to every child.

### Polymorphism

**What it means:** the same method call behaves differently depending on the actual type of the object.

**Where:** `StandardSlot`, `VipSlot`, `Client`, `Admin`, `Slot`, `Appointment`, `Main`

**How it is used:** `calculatePrice()` is declared once in `Slot` and overridden in each child class.

```java
// StandardSlot.java
@Override public double calculatePrice() { return getBasePrice(); }

// VipSlot.java
@Override public double calculatePrice() { return getBasePrice() + priorityFee; }
```

The program keeps both kinds of slot in one `List<Slot>`. When `Main` loops over the list and calls `s.calculatePrice()`, Java runs the right version for each object at runtime, so a Standard slot shows 300.00 and a Priority slot shows 500.00 without any type checking. The same idea applies to `getType()` in the slots, `displayProfile()` in `Client` and `Admin`, and `displayDetails()` in `Slot` and `Appointment`.

**Benefit:** new slot types can be added without changing the code that uses slots.

### Abstraction

**What it means:** defining what must be done without saying how, and hiding the details from the rest of the program.

**Where:** the `Schedulable` interface, and the abstract classes `BookingEntity`, `User` and `Slot`

**How it is used:** `Slot` declares `calculatePrice()` and `getType()` as abstract, so every slot must provide a price and a type, but each slot decides how. The `Schedulable` interface lists what anything bookable must do: `isAvailable()`, `reserve()` and `release()`. Abstract classes cannot be created directly, so there is no such thing as a plain `Slot` or a plain `User`.

```java
public abstract double calculatePrice();
public abstract String getType();
```

Abstraction also appears in `BookingService`. `Main` only calls `svc.book(...)` and `svc.cancel(...)` and never sees the validation, conflict checks or list handling inside.

**Benefit:** the menu code stays simple, and the rules can change without touching it.

### Supporting concepts

| Concept | How it is used |
|---|---|
| Classes and objects | Each file is a class, and the program creates objects from them, such as `new Client(...)`, `new StandardSlot(...)` and `new Appointment(...)` |
| Methods | Behavior is split into small methods such as `bookSlot()`, `cancelBooking()`, `isAvailable()`, `calculatePrice()`, `validateDate()`, `validateTime()` and `search()` |
| Exception handling | Three custom exceptions are thrown for invalid actions (a booked slot, a wrong date or time format, a missing booking) and caught in `Main`, which shows a friendly message instead of crashing |
| Collections | `ArrayList<Slot>` and `ArrayList<Appointment>` store the schedule in `BookingService`, a `HashMap` keeps clients by email, and `Client` keeps an `ArrayList<Appointment>` of its bookings |

### Summary: which file shows which concept

| File | Main concept(s) |
|---|---|
| `Schedulable.java` | Abstraction |
| `BookingEntity.java` | Abstraction, Inheritance |
| `User.java` | Abstraction, Encapsulation |
| `Slot.java` | Abstraction, Encapsulation |
| `Client.java`, `Admin.java` | Inheritance, Polymorphism |
| `StandardSlot.java`, `VipSlot.java` | Inheritance, Polymorphism |
| `Appointment.java` | Encapsulation, Inheritance |
| `BookingService.java` | Encapsulation, Collections |
| `SlotUnavailableException.java`, `InvalidTimeFormatException.java`, `BookingNotFoundException.java` | Exception Handling, Inheritance |
| `Main.java` | Methods, Exception Handling, Classes and Objects |

**UML class diagram**

![UML class diagram](docs/UML-Class-Diagram.png)

## 10. Instructions for Running the Program

**Requirement:** JDK 17 or newer. Check with `javac -version`.

**In Visual Studio Code**
1. Choose **File > Open Folder** and select this project folder.
2. Open `Main.java`.
3. Click the **Run (play) button** at the top right. The program starts in the terminal at the bottom.
4. Click in that terminal, type a number and press Enter.

**From a terminal** (inside the project folder)
- Windows: `.\run.bat`
- Mac / Linux: `bash run.sh`
- Or run: `javac Main.java` and then `java Main`

**On GitHub:** choose **Code > Codespaces > Create codespace on main**. The program starts in the Codespace terminal.

**Using the program**
- Type the number of an option and press Enter. Type `0` to go back.
- *Client:* choose 1 to find and book a time, or 2 to view or cancel your bookings.
- *Admin:* choose 3 and enter the key `admin123`.

## 11. Sample Screenshots

> Add your screenshots to the `screenshots/` folder with these names and they will show here.

| Screen | Screenshot |
|---|---|
| Main menu | ![Main menu](screenshots/main-menu.png) |
| Week at a glance | ![Week at a glance](screenshots/week-view.png) |
| Booking confirmation | ![Booking](screenshots/booking.png) |
| My bookings | ![My bookings](screenshots/my-bookings.png) |
| Admin menu | ![Admin](screenshots/admin.png) |

## 12. Known Limitations

- **No database.** Data is stored in memory (`ArrayList`) and resets to the sample slots when the program closes. Nothing is saved to a file.
- **No payment gateway.** Prices and receipts are simulated inside the program.
- **Single timezone.** All dates and times use the local system timezone.
- **Basic admin security.** The admin key is a fixed value in the code, and there are no user accounts or passwords.
- **Exact-match conflicts only.** Two slots cannot share the same date and time, but slots have no length, so overlapping time ranges are not detected.

## 13. Future Improvements

- Save slots and bookings to a file or database so data is kept between runs
- Add slot duration and detect overlapping time ranges
- User accounts with passwords and a secure admin login
- A graphical or web interface
- Email or SMS confirmations and reminders
- Editing existing slots and rescheduling bookings
- Real payment integration and printable invoices

## 14. Project Contributors

| Name | GitHub |
|---|---|
| Advincula, Vreanna | [@vreanna1008](https://github.com/vreanna1008) |
| Anonuevo, Kian Zyrel | - |
| Banaag, Rainier M. | [@rainrain](https://github.com/rainrain) |
| Famisaran, John Steven | [@John-Steven08](https://github.com/John-Steven08) |

Submitted to the College of Informatics and Computing Sciences, Batangas State University - Alangilan Campus, for OOP 101.
