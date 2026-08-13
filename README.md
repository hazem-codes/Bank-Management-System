# Bank Management System

A console-based Bank Management System written in C++ that allows managing client accounts, system users, and performing basic banking transactions, secured with a role-based permissions system. Data is stored and persisted using plain text files (no database required).

## Features

- **Authentication**
  - Login screen with username/password validation
  - Retry loop on invalid credentials
  - Session-based current user context (`CurrentUser`)

- **Client Management**
  - Add new clients (with duplicate account number validation)
  - Update existing client information
  - Delete clients (soft delete with mark-for-delete flag)
  - Search for a client by account number
  - List all clients in a formatted table view

- **Transactions**
  - Deposit money into a client account
  - Withdraw money with balance validation (prevents overdraft)
  - Show total balances across all clients

- **User Management**
  - Add new system users with customizable permissions
  - Update existing user info and permissions
  - Delete users (Admin account protected from deletion/update)
  - Search for a user by username
  - List all users in a formatted table view

- **Role-Based Permissions System**
  - Bitwise permission flags (`enMainMenuePermissions`) for granular access control
  - Full access mode (`eAll`) for admin-level users
  - Per-screen access checks (`CheckAccessPermission`) instead of a single centralized check
  - Access Denied screen shown when a user lacks required permissions

- **Data Persistence**
  - Client records saved/loaded from `Clients.txt`
  - User records saved/loaded from `Users.txt`
  - Custom delimiter-based file format (`#//#`) for storing structured data

## Menu Structure

Main Menu
1. Show Client List
2. Add New Client
3. Delete Client
4. Update Client Info
5. Find Client
6. Transactions Menu
7. Manage Users
8. Logout

Transactions Menu
1. Deposit
2. Withdraw
3. Total Balances
4. Back to Main Menu

Manage Users Menu
1. List Users
2. Add New User
3. Delete User
4. Update User
5. Find User
6. Back to Main Menu

## Permissions Reference

| Permission | Value | Description |
|---|---|---|
| eAll | -1 | Full access to all features |
| pListClients | 1 | View client list |
| pAddNewClient | 2 | Add new clients |
| pDeleteClient | 4 | Delete clients |
| pUpdateClients | 8 | Update client info |
| pFindClient | 16 | Search for clients |
| pTranactions | 32 | Access transactions menu |
| pManageUsers | 64 | Access user management menu |

## Tech Stack

- Language: C++
- Storage: Plain text files (`Clients.txt`, `Users.txt`)
- Libraries: `iostream`, `fstream`, `string`, `vector`, `iomanip`

## How to Run

1. Clone the repository
2. Compile the source file using any C++ compiler (e.g., g++):
   ```
   g++ Bank-Management-System.cpp -o BankSystem
   ```
3. Run the executable:
   ```
   ./BankSystem
   ```
4. Make sure `Clients.txt` and `Users.txt` exist in the same directory as the executable (create empty files if they don't exist yet, with at least one user record to be able to log in)

## Data File Format

**Clients.txt** — each line represents one client record, fields separated by `#//#`:
```
AccountNumber#//#PinCode#//#Name#//#Phone#//#AccountBalance
```
Example:
```
L106#//#1820#//#Nasser Al-Subaie#//#0545177705#//#17669.48
```

**Users.txt** — each line represents one user record, fields separated by `#//#`:
```
Username#//#Password#//#Permissions
```
Example:
```
Admin#//#1234#//#-1
```

## Author

Developed by Hazem AlAbo Hosean — Computer Science student, Islamic University of Madinah.
GitHub: [https://github.com/hazem-codes/](https://github.com/hazem-codes/)
