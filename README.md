# FleetFlow

**Vehicle Rental Service Low-Level Design**

An object-oriented design in Java for a multi-branch vehicle rental service with hourly bookings, pluggable vehicle selection, and fallback to other branches.

## Business problem
Rental companies lose revenue when a customer is turned away at one branch while the same vehicle type sits idle at another. They also need a clear real-time view of what's booked and what's free across the city.

## The problem
Design a system that can:
- onboard new branches and add vehicles of existing types to a branch,
- book a vehicle type for a time slot (in 1-hour multiples, before the start time),
- pick the lowest-priced vehicle by default, with the selection rule easy to swap,
- fall back to another branch when the chosen branch has nothing available,
- show currently booked and available vehicles across all branches.

## The solution
- **Domain model:** `Branch`, `VehicleType`, `Booking`.
- **Services:** `InventoryService` (branches and vehicles), `BookingService` (availability and bookings), `ReportingService` (system-wide view).
- **Strategy pattern:** `BookingStrategy` with a default `PriceBasedStrategy`; new strategies (nearest branch, highest rating) can be added without changing the booking flow.
- **Branch fallback:** if a branch is fully booked, the strategy picks the next best branch.
- `FlipkartDemo.java` runs an end-to-end scenario.

![Design](https://github.com/user-attachments/assets/f18ec8af-044d-4333-ba87-a565e43ea2c5)

## Impact
- Fewer lost bookings, because demand is redirected to branches with free vehicles.
- Better fleet utilization across branches.
- Pricing and selection rules can change without rewriting core booking logic.

## Tech stack
Java, object-oriented design, Strategy pattern

## How to run
```bash
javac *.java
java FlipkartDemo
```
