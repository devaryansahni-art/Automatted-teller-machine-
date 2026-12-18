# Automated Teller Machine (ATM) – Java Console Application

A simple command-line ATM simulator written in Java. It uses an **SQLite** database (via JDBC) to store login credentials, the account balance and issued credit card numbers. The project was built with **NetBeans (Ant)**.

## Features

- PIN + password login
- View account balance
- Withdraw money (rejected if the amount exceeds the balance)
- Deposit money
- Apply for a credit card (a card number is generated and stored)
- Change PIN
- Exit

## Project Structure

```
Automatted teller machine/
├── src/
│   ├── login.java        # Entry point (main) – authenticates the user
│   ├── Menu.java         # Console menu, routes to each feature
│   ├── balance.java      # View balance
│   ├── Withdraw.java     # Withdraw money
│   ├── Deposit.java      # Deposit money
│   ├── Creditcard.java   # Apply for a credit card
│   ├── ChangePin.java    # Change PIN
│   ├── Exit.java         # Exit option
│   └── automatted/teller/machine/AutomattedTellerMachine.java  # Empty NetBeans stub
├── nbproject/            # NetBeans project configuration
├── build.xml             # Ant build script
└── manifest.mf
```

## Requirements

- JDK 8 or newer (the NetBeans config references JDK 21)
- [sqlite-jdbc](https://github.com/xerial/sqlite-jdbc) driver (the project is configured for `sqlite-jdbc-3.34.0.jar`)
- NetBeans IDE (optional, but recommended)

## Database Setup

The code connects to a hard-coded database path:

```
jdbc:sqlite:C://Atm//atm.db
```

Create the folder `C:\Atm\` and an `atm.db` file in it with the tables below. The schema is inferred from the queries in the source code; the column types are assumptions.

```sql
CREATE TABLE login (
    pin      INTEGER,
    password TEXT
);

CREATE TABLE user (
    custid  INTEGER PRIMARY KEY,
    balance INTEGER
);

CREATE TABLE credit (
    cardno INTEGER
);

-- Sample data (demo credentials)
INSERT INTO login VALUES (1234, '12joker34');
INSERT INTO user  VALUES (1, 10000);
```

> Balance operations always target the row with `custid = 1`, so the app supports a single account.

## How to Run

### In NetBeans
1. Open the `Automatted teller machine` folder as a NetBeans project.
2. Add the `sqlite-jdbc` JAR to the project libraries (Project Properties → Libraries) and fix the path if it differs from `C:\Program Files\Java\jdk-21\lib\`.
3. Make sure `C:\Atm\atm.db` exists (see above).
4. Right-click `login.java` → **Run File**.

### From the command line
```bash
cd "Automatted teller machine/src"
javac -cp path/to/sqlite-jdbc-3.34.0.jar *.java
java  -cp .:path/to/sqlite-jdbc-3.34.0.jar login      # use ; instead of : on Windows
```

`login` is the entry point. Running `AutomattedTellerMachine` does nothing, as its `main` is empty.

## Usage

```
==================================
Welcome user to the ATM
Enter the PIN
Enter the password
```

After a successful login the menu appears:

```
1. View Balance
2. Withdraw amount
3. Deposit Amount
4. Apply credit card
5. Change PIN
6. Exit
```

Enter the number of the option you want.

**Demo login credentials:** PIN `1234`, password `12joker34` (these are only valid if you insert them into the `login` table as shown above).

## Known Limitations

- The database path is hard-coded and Windows-specific (`C://Atm//atm.db`).
- The menu runs once per login; it does not loop back after an action.
- Only a single account (`custid = 1`) is supported.
- Credit card numbers are random integers (0–999), not real card numbers, and are not checked for duplicates.
- PINs and passwords are stored in plain text and the login does not limit attempts. This is fine for a learning project but not for real use.
- `ChangePin` runs `update login set pin=?` without a `WHERE` clause, so it changes the PIN for every row in the table.

## Ideas for Improvement

- Loop the menu until the user chooses Exit
- Use a configurable, relative database path
- Hash passwords/PINs and limit failed login attempts
- Support multiple accounts and transaction history
- Add input validation (negative amounts, non-numeric input)

## Author

Aryan
