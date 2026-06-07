# movieticketbooking

# Movie Ticket Booking System

A console-based movie ticket booking app built in **C# (.NET 8)**.

---

## What It Does

- Register and login as a customer
- Book movie tickets (movie → theater → show → seat → payment)
- Pay via UPI or Card wallet
- Get a printed ticket with unique ID
- All data saved to text files

---

## Requirements

- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Visual Studio Code](https://code.visualstudio.com/) with the **C#** extension

---

## How to Run

```bash
dotnet new console -n MovieBookingSystem
cd MovieBookingSystem
dotnet run
```

---

## Project Structure

```
MovieBookingSystem/
├── Models/
│   ├── Customer.cs
│   ├── Wallet.cs
│   ├── Seat.cs
│   ├── Ticket.cs
│   └── Transaction.cs
├── Services/
│   ├── CustomerService.cs
│   ├── MovieService.cs
│   ├── TheaterService.cs
│   ├── ShowService.cs
│   ├── SeatService.cs
│   ├── WalletService.cs
│   ├── PaymentService.cs
│   ├── TicketService.cs
│   └── TransactionService.cs
├── Exceptions/
│   └── BookingExceptions.cs
├── data/                  ← auto-created on first run
└── Program.cs
```

---

## Booking Steps

1. Select Movie
2. Select Theater
3. Select Show Time
4. Select Seat Category
5. Pick Seats
6. View Total Amount
7. Choose Payment (UPI / Card)
8. Payment Validated & Deducted
9. Ticket ID Generated
10. Records Saved
11. Ticket Displayed
12. Return to Menu

---

## Seats & Pricing

```
Recliner  (Rs.400) : R1 – R10
Exclusive (Rs.250) : E1 – E10
Classic   (Rs.150) : C1 – C10
```

---

## Data Files (in `data/`)

| File | Stores |
|---|---|
| `customers.txt` | Customer name, email, phone |
| `wallets.txt` | UPI and Card balances |
| `movies.txt` | Movie list |
| `theaters.txt` | Theater list |
| `shows.txt` | Show times |
| `seats.txt` | Seat availability |
| `tickets.txt` | Booked tickets |
| `transactions.txt` | Payment history |

---

## Sample Ticket

```
================================
        MOVIE TICKET
================================
Ticket ID  : TKT-20250607-1001
Customer   : Snigdha
Movie      : OG
Theater    : PVR Hyderabad
Show       : 6:00 PM
Seats      : R1, R3, R4
Category   : Recliner
Amount     : Rs.1200.00
Payment    : UPI
Date/Time  : 2025-06-07 18:45:22
================================
```

---

## Tech

- **C# 12 / .NET 8**
- **Storage:** Plain `.txt` files
- **IDE:** VS Code
