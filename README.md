# Bank Management System

A console-based Bank Management System written in C++ that allows managing client accounts and performing basic banking transactions. Client data is stored and persisted using plain text files (no database required).

## Features

- **Client Management**
  - Add new clients
  - Update existing client information
  - Delete clients (soft delete with mark-for-delete flag)
  - Search for a client by account number
  - List all clients in a formatted table view

- **Transactions**
  - Deposit money into a client account
  - Withdraw money with balance validation (prevents overdraft)
  - Show total balances across all clients

- **Data Persistence**
  - Client records are saved/loaded from Clients.txt
  - Custom delimiter-based file format (#//#) for storing structured data

## Menu Structure

Main Menu
1. Show Client List
2. Add New Client
3. Delete Client
4. Update Client Info
5. Find Client
6. Transactions Menu
7. Exit

Transactions Menu
1. Deposit
2. Withdraw
3. Total Balances
4. Back to Main Menu

## Tech Stack

- Language: C++
- Storage: Plain text files (Clients.txt)
- Libraries: iostream, fstream, string, vector, iomanip

## How to Run

1. Clone the repository
2. Compile the source file using any C++ compiler (e.g., g++):
   g++ Bank-Management-System.cpp -o BankSystem
3. Run the executable:
   ./BankSystem
4. Make sure Clients.txt exists in the same directory as the executable (create an empty file if it doesn't exist yet)

## Data File Format

Each line in Clients.txt represents one client record, with fields separated by #//#:

AccountNumber#//#PinCode#//#Name#//#Phone#//#AccountBalance

Example:
L106#//#1820#//#Nasser Al-Subaie#//#0545177705#//#17669.48

## Planned Features

- [ ] User management (add/edit/delete system users)
- [ ] Role-based permissions system
- [ ] Login/authentication screen

## Author

Developed by Hazem AlAbo Hosean — Computer Science student, Islamic University of Madinah.
GitHub: https://github.com/hazem-codes/