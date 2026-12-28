# ATM Withdrawal System

A small Java console simulation of a single withdrawal from an in-memory account. **Status: educational example, not a real ATM or banking application.**

## Goals

- Demonstrate a simple account operation and balance update.
- Handle invalid numeric input, non-positive withdrawals, and insufficient funds.
- Show a custom checked exception and cleanup/reporting in a `finally` block.

## Architecture and how it works

- `ATMSimulation` prompts for one withdrawal amount and handles input/parsing and error messages.
- `BankAccount` holds an in-memory balance and rejects amounts that are not positive or exceed the available balance.
- `InsufficientFundsException` represents an attempted withdrawal larger than the available balance.
- Each run starts with a hard-coded balance of **$1,000.00**. The `finally` block prints the final balance and closes the scanner whether the withdrawal succeeds or fails.

## Build and run

Install a JDK, then run from the repository directory:

```bash
javac *.java
java ATMSimulation
```

Enter one amount when prompted. Manual cases to try are `100` (successful withdrawal), `0` or `-1` (non-positive amount), `2000` (insufficient funds), and `abc` (not a number). No automated test suite or third-party dependencies are included; these are suggested manual checks, not recorded test results.

## Screenshots

No screenshots are included. The app runs in a terminal; a screenshot of synthetic console output can be added later.

## Limitations and precautions

The balance exists only in memory and resets to $1,000 each run. There is no card/PIN authentication, account selection, persistence, transaction history, bank connection, or cash/device interaction. The sample uses Java `double` for amounts and does not define a production currency or rounding policy. It is not suitable for real financial use or for storing real customer information.

## Project value and possible next steps

The example illustrates exception handling and a small separation between a console driver and account logic. Improvements could include automated unit tests, a money-safe type and explicit currency/rounding rules, and a separate persistence layer if the project grows beyond a simulation. Any real financial use would require a completely separate, professionally reviewed security and compliance design.
