# Banking Management App

A milestone-based Java 25 console application for managing customers, bank accounts, deposits, withdrawals, atomic fund transfers, and transaction histories backed by **MySQL** and **JDBC**, complete with **Java 8 Streams** summaries and **JUnit 5 + Mockito** unit tests.

## Features

- **Customer & Account Management**: Create customers with unique 6-digit IDs, enforce unique emails, open `Savings` or `Current` accounts with unique 10-digit account numbers, and view linked accounts.
- **Deposits, Withdrawals & Balance Checks**: Business rule validation for positive amounts and overdraft protection with custom checked exceptions (`InvalidAccountException`, `InsufficientBalanceException`).
- **Atomic Fund Transfers**: Uses JDBC transaction management (`setAutoCommit(false)`, `commit()`, `rollback()`) to debit the sender, credit the receiver, and log linked `TRANSFER_DEBIT` / `TRANSFER_CREDIT` entries under a shared `TXN-XXXXXXXX` reference.
- **Transaction History**: Retrieves ordered transaction records using parameterized SQL `INNER JOIN` queries across `transactions`, `accounts`, and `customers`.
- **Account Summaries**: Computes total transactions, total credits, total debits, net cash flow, and largest transaction using Java 8 Streams and Lambdas.
- **Unit Testing**: Includes a JUnit 5 and Mockito test suite (`BankingOperationsTest`) verifying CRUD operations, business rules, stream summaries, and JDBC rollback behavior without requiring a live database.

## Tech Stack

- **Language**: Java 25
- **Build Tool**: Apache Maven (`maven-compiler-plugin`, `maven-surefire-plugin`, `exec-maven-plugin`)
- **Database**: MySQL & JDBC (`mysql-connector-j 8.3.0`)
- **Testing**: JUnit 5 (`5.11.4`), Mockito (`5.15.2`)
- **IDE**: Spring Tool Suite (STS) / Eclipse

## Project Structure

```text
BankingManagementSystem/
├── pom.xml
├── resources/
│   ├── db.properties          # Local MySQL credentials (ignored by .gitignore)
│   └── schema.sql             # Database & table creation script
├── src/
│   └── com/banking/
│       ├── Main.java
│       ├── BankOperations.java
│       ├── database/
│       │   └── DBConnection.java
│       ├── exception/
│       │   ├── InsufficientBalanceException.java
│       │   └── InvalidAccountException.java
│       ├── model/
│       │   ├── Account.java
│       │   ├── CurrentAccount.java
│       │   ├── Customer.java
│       │   ├── SavingsAccount.java
│       │   ├── Transaction.java
│       │   └── TransactionSummary.java
│       ├── operations/
│       │   └── BankingOperations.java
│       └── utility/
│           ├── AccountNumberGenerator.java
│           └── InputUtility.java
└── test/
    └── com/banking/operations/
        └── BankingOperationsTest.java
```

## Setup & Installation

### 1. Create the MySQL Database
Open MySQL Workbench (or the MySQL CLI) and run `resources/schema.sql` to create `banking_db` along with the `customers`, `accounts`, and `transactions` tables.

### 2. Configure Database Credentials
Create `resources/db.properties` (this file is excluded from Git via `.gitignore`):

```properties
db.url=jdbc:mysql://localhost:3306/banking_db?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
db.username=root
db.password=YOUR_MYSQL_PASSWORD
```

### 3. Build, Run & Test

```bash
# Run unit tests (JUnit 5 + Mockito)
mvn test

# Run the console application
mvn exec:java
```

*(In STS/Eclipse: right-click `Main.java` → **Run As → Java Application**, or right-click `BankingOperationsTest.java` → **Run As → JUnit Test**.)*

## Console Menu

1. Create Customer
2. Create Bank Account (`Savings` / `Current`)
3. View Customer Details & Linked Accounts
4. Deposit Money
5. Withdraw Money
6. Check Account Balance
7. Transfer Money
8. View Transaction History & Summary
9. Exit

## Milestones Completed

| Milestone | Focus Area |
| --- | --- |
| 1–2 | Core OOP domain models, custom exceptions, console menu & `InputUtility` |
| 3 | `AccountNumberGenerator` and customer/account workflows |
| 4 | MySQL schema (`banking_db`), `mysql-connector-j`, and `DBConnection` |
| 5 | Persistent customer & account CRUD (`PreparedStatement`, `ResultSet`) |
| 6 | Deposit, withdrawal & balance validation with transaction logging |
| 7 | Atomic fund transfers (`commit` / `rollback`) |
| 8 | Transaction history via SQL `JOIN` & Java Collections |
| 9 | Transaction summaries with Java 8 Streams & Lambdas |
| 10 | Edge-case validation and JUnit 5 / Mockito test suite |
