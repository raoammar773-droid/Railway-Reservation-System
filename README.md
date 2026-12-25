# 🚆 Railway Reservation System — Digital Ticketing Hub

An Object-Oriented **Railway Reservation System** built in **C++** that simulates a complete digital railway ticketing workflow—from passenger ticket booking and automated fare calculation to digital receipt generation, cancellations, and persistent file storage.

![Railway Reservation System Showcase](project.jpeg)

---

## ✨ Key Modules & Features

- **🧭 Main Menu & Navigation (`01`)**
  - Clean console interface providing quick access to ticket booking, viewing records, checking train schedules, and cancelling reservations.
- **🎫 Passenger Booking Process (`02`)**
  - Collects passenger full name, origin & destination stations, train selection (e.g., `101 Express | Khyber Mail`), journey date, and seat count with booking confirmation.
- **🧾 Digital Printed Ticket Output (`03`)**
  - Generates a formatted digital ticket receipt containing unique **Booking ID**, **PNR**, passenger info, coach & seat numbers, and automated fare + tax breakdown.
- **🔄 Reservation Cancellation & Refunds (`04`)**
  - Searches active bookings by `Booking ID`, displays reservation details, confirms cancellation, updates status to `Cancelled`, and processes fare refunds.
- **💾 Persistent File Storage (`05`)**
  - Uses C++ file handling (`bookings.txt`) to store, retrieve, and update all reservation records across sessions.

---

## 🛠️ Tech Stack

- **Language:** C++ (Object-Oriented Programming)
- **Storage:** Text File Handling (`bookings.txt`)
- **IDE / Compiler:** Dev-C++ / GCC (`Makefile.win`)

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/raoammar773-droid/Railway-Reservation-System.git](https://github.com/raoammar773-droid/Railway-Reservation-System.git)
