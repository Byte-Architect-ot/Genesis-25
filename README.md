# WiseVault — C++17 & SQLite3 Bank Management System

**WiseVault** is a modular, console-based banking engine written in **C++17**, backed by an embedded **SQLite3** relational database and **SHA-256** credential hashing via **PicoSHA2**. It models multi-role banking workflows (Customer and Administrator), polymorphic account rules (`SavingsAccount` and `CurrentAccount` with overdraft protection), and atomic ACID ledger operations (`deposit`, `withdraw`, `transfer`).

> For a deep dive into OOP pillars (and their subtypes), smart vs. raw pointers, RAII, SQLite3 prepared-statement internals, SHA-256 mechanics, and design trade-offs, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Table of Contents

1. [Features & Workflows](#1-features--workflows)
2. [Technology Stack & Rationale](#2-technology-stack--rationale)
3. [Project Structure & File Inventory](#3-project-structure--file-inventory)
4. [System Architecture & Execution Flow](#4-system-architecture--execution-flow)
5. [Database Schema & Relational Design](#5-database-schema--relational-design)
6. [Build System (CMake) & Dependencies](#6-build-system-cmake--dependencies)
7. [Building & Running](#7-building--running)
8. [Dormant & Legacy Artifacts](#8-dormant--legacy-artifacts)

---

## 1. Features & Workflows

### Authentication & Role-Based Access Control (RBAC)
- **User Registration**: Creates a standard `"USER"` account with non-empty field validation, unique username enforcement, and SHA-256 password hashing.
- **Role-Based Login**: Authenticates credentials against stored SHA-256 digests and dispatches to either:
  - **Admin Menu** (`role == "ADMIN"`): System-wide visibility across users, accounts, and account ledgers.
  - **User Menu** (`role == "USER"`): Personal account creation and financial operations.
- **Auto-Seeded Administrator**: On startup, `Database::ensureAdminUser()` checks for `"admin"` and creates the default admin record (`admin` / `admin`) if absent.

### Customer Operations (`userMenu`)
| Action | Handler | Behavior |
| :--- | :--- | :--- |
| **List Accounts** | `BankSystem::userListAccounts` | Displays all accounts owned by the logged-in user (`id`, `account_number`, `account_type`, `balance`). |
| **Open New Account** | `BankSystem::userOpenAccount` | Creates a `SAVINGS` or `CURRENT` account with a sequential `AC000001`-format number and a default `500.00` opening balance. |
| **Deposit** | `BankSystem::userDeposit` | Credits a positive amount (`>= 1.0` via CLI) inside a SQLite transaction and logs a `DEPOSIT` entry. |
| **Withdraw** | `BankSystem::userWithdraw` | Enforces polymorphic `canWithdraw(amount)` rules (`SavingsAccount`: balance check; `CurrentAccount`: balance + `5000.0` overdraft) inside an ACID transaction and logs `WITHDRAW`. |
| **Transfer** | `BankSystem::userTransfer` | Transfers funds from a user-selected source account to a target account number (`toAccNo`), blocking self-transfers and insufficient-fund debits atomically, and logs `TRANSFER`. |
| **Transactions** | `BankSystem::userTransactions` | Lists chronological transaction history where the selected account is either `from_account_id` or `to_account_id`. |

### Administrator Operations (`adminMenu`)
| Action | Handler | Behavior |
| :--- | :--- | :--- |
| **View Users** | `BankSystem::adminViewUsers` | Lists every registered user (`id`, `username`, `full_name`, `role`). Password hashes are omitted from CLI output. |
| **View Accounts** | `BankSystem::adminViewAccounts` | Joins `accounts` and `users` to display account IDs, numbers, types, owner metadata, and formatted balances. |
| **View Account Transactions** | `BankSystem::adminViewAccountTransactions` | Looks up any account by `account_number` and displays its full transaction history. |

---

## 2. Technology Stack & Rationale

| Technology / Library | Purpose in WiseVault | Why It Was Chosen |
| :--- | :--- | :--- |
| **C++17** | Core application, domain model, memory management | Provides `std::unique_ptr`, `std::optional`, `std::filesystem`, `= default`/`= delete`, and zero-overhead abstractions for deterministic CLI performance. |
| **SQLite3 (C API)** | Embedded relational persistence & ACID transactions | Serverless, single-file database (`data/bank.db`) requiring no external DB daemon; supports prepared statements (`sqlite3_prepare_v2`) and atomic `BEGIN`/`COMMIT`/`ROLLBACK`. |
| **PicoSHA2** (`third_party/picosha2.h`) | 256-bit cryptographic password hashing | Self-contained, header-only FIPS 180-4 SHA-256 implementation with zero external link dependencies (like OpenSSL) required at build time. |
| **CMake (3.16+)** | Cross-platform build orchestration | Standard target-based C++ build generator (`find_package(SQLite3 REQUIRED)`, scoped include directories, C++17 enforcement). |
| **C++ STL** | Containers, formatting, time, I/O safety | `std::vector` (collections), `std::string` (text), `std::ostringstream` / `std::iomanip` (zero-padded IDs & currency precision), `std::optional` (session state), `<limits>` (stream sanitization). |

---

## 3. Project Structure & File Inventory

### Directory Layout
```text
Genesis-25/
├── CMakeLists.txt              # Build configuration for WiseVault target
├── vcpkg.json                  # Package manifest metadata
├── build.sh / build.txt        # Build helper script & commands
├── run.sh / run.txt            # Run helper script & commands
├── dependencies.txt            # Prerequisite notes
├── README.md                   # Project documentation (this file)
├── ARCHITECTURE.md             # Deep dive into OOP, memory, SQLite3 & internals
├── include/                    # Public class declarations (.hpp)
│   ├── Application.hpp         # Top-level application facade
│   ├── BankSystem.hpp          # CLI controller & menu orchestration
│   ├── Database.hpp            # SQLite3 persistence & transaction manager
│   ├── User.hpp                # User entity declaration
│   ├── Account.hpp             # Abstract Account + SavingsAccount + CurrentAccount
│   ├── Transaction.hpp         # Transaction ledger entity
│   └── Loan.hpp                # Loan entity (compiled, unintegrated)
├── src/                        # Translation units / implementations (.cpp)
│   ├── main.cpp                # Entry point & data/ directory bootstrap
│   ├── Application.cpp         # Application::run() delegation
│   ├── BankSystem.cpp          # Menus, input validation, CLI formatting
│   ├── Database.cpp            # SQLite3 queries, factory, SHA-256, ACID ops
│   ├── User.cpp                # User methods
│   ├── Account.cpp             # Account, SavingsAccount, CurrentAccount logic
│   ├── Transaction.cpp         # Transaction methods
│   └── Loan.cpp                # Loan methods
├── third_party/                # Vendored external headers
│   ├── picosha2.h              # Header-only SHA-256 implementation
│   └── json.hpp                # Empty 0-byte placeholder file
└── data/                       # Runtime persistence & legacy flat files
    ├── bank.db                 # SQLite database (created at runtime)
    ├── accounts.txt            # Legacy flat-file data artifact
    └── users.txt               # Legacy flat-file data artifact
```

### Why This File Structure Is Used

1. **Header / Source Separation (`include/` vs. `src/`)**:
   - **Faster Incremental Builds**: Each `.cpp` file compiles into an independent translation unit (`.o`/`.obj`). Modifying logic inside `Database.cpp` or `BankSystem.cpp` does not force recompilation of `User.cpp`, `Account.cpp`, or `Transaction.cpp` unless a `.hpp` signature changes.
   - **Encapsulation Boundary**: Callers include only `.hpp` declarations; SQLite3 implementation helpers (`makeAccountObject`) and formatting details remain private to `.cpp` files.
   - **ODR Compliance**: Separating declarations and definitions prevents One Definition Rule violations across multiple translation units, while include guards (`#ifndef ... #define ... #endif`) prevent double-inclusion within a single translation unit.
2. **Isolated `third_party/` Directory**:
   - Keeps external code (`picosha2.h`) separate from first-party modules, making licensing, auditing, and replacement straightforward without polluting `include/`.
3. **Dedicated `data/` Directory**:
   - Isolates mutable runtime state (`data/bank.db`) from source code. `src/main.cpp` guarantees the directory exists via `std::filesystem::create_directories("data")` before `Database` attempts `sqlite3_open("data/bank.db", &db)`.

### Per-File Responsibilities

| File | Role | Key Symbols |
| :--- | :--- | :--- |
| [src/main.cpp](src/main.cpp) | Program entry point | `main()`, `std::filesystem::create_directories("data")` |
| [include/Application.hpp](include/Application.hpp), [src/Application.cpp](src/Application.cpp) | Thin bootstrap wrapper isolating `main()` from `BankSystem` | `Application`, `Application::run()` |
| [include/BankSystem.hpp](include/BankSystem.hpp), [src/BankSystem.cpp](src/BankSystem.cpp) | CLI presentation layer, input validation, session state | `BankSystem`, `currentUser`, `readInt`, `readDouble`, `readLine`, `pickUserAccount` |
| [include/Database.hpp](include/Database.hpp), [src/Database.cpp](src/Database.cpp) | Data Access Layer (DAL), SQLite3 RAII wrapper, account factory, hashing | `Database`, `makeAccountObject`, `registerUser`, `authenticate`, `deposit`, `withdraw`, `transfer` |
| [include/User.hpp](include/User.hpp), [src/User.cpp](src/User.cpp) | User credential & role model | `User` (`id`, `username`, `passwordHash`, `fullName`, `role`) |
| [include/Account.hpp](include/Account.hpp), [src/Account.cpp](src/Account.cpp) | Polymorphic account hierarchy & withdrawal rules | `Account` (abstract), `SavingsAccount`, `CurrentAccount` |
| [include/Transaction.hpp](include/Transaction.hpp), [src/Transaction.cpp](src/Transaction.cpp) | Immutable-style audit record DTO | `Transaction` (`id`, `type`, `fromAccountId`, `toAccountId`, `amount`, `timestamp`) |
| [include/Loan.hpp](include/Loan.hpp), [src/Loan.cpp](src/Loan.cpp) | Standalone loan domain entity (currently unused by UI/DB) | `Loan` (`id`, `userId`, `amount`, `interestRate`, `status`) |
| [third_party/picosha2.h](third_party/picosha2.h) | Cryptographic SHA-256 digest computation | `picosha2::hash256_hex_string()` |

---

## 4. System Architecture & Execution Flow

WiseVault follows a **3-tier layered architecture** within a single synchronous process:

```mermaid
flowchart TD
    Main["main.cpp<br/>(Bootstraps data/ directory)"] --> App["Application<br/>(Entry Facade)"]
    App --> UI["BankSystem<br/>(Presentation & Session Controller)"]
    UI --> Domain["Domain Models<br/>(User, Account, SavingsAccount, CurrentAccount, Transaction)"]
    UI --> DAL["Database<br/>(Data Access & Transaction Engine)"]
    DAL --> Domain
    DAL --> SQLite["SQLite3 C API<br/>(data/bank.db)"]
    DAL --> Crypto["PicoSHA2<br/>(SHA-256 Digest)"]
```

### Layer Responsibilities
1. **Bootstrap & Entry Layer (`main.cpp`, `Application`)**: Ensures `data/` exists, constructs `Application` (which recursively constructs `BankSystem` -> `Database` -> opens `data/bank.db`, creates tables, and seeds `admin`), and starts the menu loop.
2. **Presentation & Control Layer (`BankSystem`)**: Owns `std::optional<User> currentUser` to track authentication state, validates console I/O (`readInt`, `readDouble`, `readLine`), renders role-specific menus, and delegates state mutations to `Database`.
3. **Domain Layer (`User`, `Account`, `SavingsAccount`, `CurrentAccount`, `Transaction`)**: Encapsulates entity data and enforces account-type-specific withdrawal rules (`canWithdraw`) via virtual dispatch.
4. **Persistence Layer (`Database`)**: Owns the `sqlite3*` connection, executes parameterized queries, reconstructs polymorphic `std::unique_ptr<Account>` instances from database rows, hashes passwords, and wraps multi-step financial mutations in SQLite transactions.

### Example End-to-End Flow: Fund Transfer
```mermaid
sequenceDiagram
    actor User as Customer (CLI)
    participant BS as BankSystem
    participant DB as Database
    participant Acc as SavingsAccount / CurrentAccount
    participant SQL as SQLite3 (data/bank.db)

    User->>BS: Select Transfer, pick source account, enter toAccNo & amount
    BS->>DB: transfer(fromAccountId, toAccNo, amount, err)
    DB->>SQL: BEGIN TRANSACTION;
    DB->>SQL: SELECT ... WHERE a.id = ? (fromAcc)
    DB->>SQL: SELECT ... WHERE a.account_number = ? (toAcc)
    DB->>DB: Check toAcc->getAccountId() != fromAcc->getAccountId()
    DB->>Acc: fromAcc->canWithdraw(amount)
    alt Rule Fails or Error
        DB->>SQL: ROLLBACK;
        DB-->>BS: return false (with err)
    else Valid Transfer
        DB->>SQL: UPDATE accounts SET balance = ? WHERE id = ? (debit source)
        DB->>SQL: UPDATE accounts SET balance = ? WHERE id = ? (credit target)
        DB->>SQL: INSERT INTO transactions (...) VALUES ('TRANSFER', ...)
        DB->>SQL: COMMIT;
        DB-->>BS: return true
    end
```

---

## 5. Database Schema & Relational Design

`Database::ensureTables()` initializes 3 tables in `data/bank.db` with `CREATE TABLE IF NOT EXISTS`:

```mermaid
erDiagram
    USERS ||--o{ ACCOUNTS : owns
    ACCOUNTS ||--o{ TRANSACTIONS : "from_account_id / to_account_id"

    USERS {
        INTEGER id PK "AUTOINCREMENT"
        TEXT username UK "NOT NULL"
        TEXT password_hash "NOT NULL (64-char SHA-256 hex)"
        TEXT full_name "NOT NULL"
        TEXT role "NOT NULL ('USER' | 'ADMIN')"
    }

    ACCOUNTS {
        INTEGER id PK "AUTOINCREMENT"
        INTEGER user_id FK "NOT NULL -> users(id)"
        TEXT account_number UK "NOT NULL (e.g. AC000001)"
        TEXT account_type "NOT NULL ('SAVINGS' | 'CURRENT')"
        REAL balance "NOT NULL DEFAULT 0.0"
    }

    TRANSACTIONS {
        INTEGER id PK "AUTOINCREMENT"
        TEXT type "NOT NULL ('DEPOSIT' | 'WITHDRAW' | 'TRANSFER')"
        INTEGER from_account_id "NULLABLE (NULL for DEPOSIT)"
        INTEGER to_account_id "NULLABLE (NULL for WITHDRAW)"
        REAL amount "NOT NULL"
        TEXT timestamp "NOT NULL (YYYY-MM-DD HH:MM:SS)"
    }
```

### Key Schema Details
- **`transactions` Nullable Foreign References**:
  - `DEPOSIT` inserts `fromAccountId = 0`, which `Database::insertTransaction` binds as SQL `NULL` (`sqlite3_bind_null`), while `to_account_id` holds the credited account ID.
  - `WITHDRAW` sets `from_account_id` to the debited account ID and binds `to_account_id` as SQL `NULL`.
  - `TRANSFER` populates both `from_account_id` and `to_account_id`.
  - When reading history back (`getTransactionsForAccount`), `IFNULL(from_account_id, 0)` and `IFNULL(to_account_id, 0)` normalize SQL `NULL` back to `0` for C++ `int` fields.
- **Account Number Format**: `Database::makeAccountNumberFromId` formats `MAX(id) + 1` as `"AC"` + 6 zero-padded digits (`AC000001`, `AC000002`, etc.).

---

## 6. Build System (CMake) & Dependencies

### Line-by-Line Breakdown of [CMakeLists.txt](CMakeLists.txt)

```cmake
cmake_minimum_required(VERSION 3.16)
project(WiseVault)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
```
- Requires CMake 3.16+ and enforces C++17 (`CMAKE_CXX_STANDARD_REQUIRED ON` prevents CMake from silently falling back to C++14/11 if the compiler lacks C++17).

```cmake
find_package(SQLite3 REQUIRED)
```
- Uses CMake's built-in `FindSQLite3` module (or toolchain config) to locate `sqlite3.h` and the SQLite3 library, exposing the imported target `SQLite::SQLite3`. Build configuration aborts immediately if SQLite3 dev headers/libs are missing.

```cmake
add_executable(WiseVault
    src/main.cpp
    src/Application.cpp
    src/BankSystem.cpp
    src/Database.cpp
    src/User.cpp
    src/Account.cpp
    src/Transaction.cpp
    src/Loan.cpp
)
```
- Compiles all 8 source files into the `WiseVault` executable target.

```cmake
target_include_directories(WiseVault PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/third_party
)

target_link_libraries(WiseVault PRIVATE
    SQLite::SQLite3
)
```
- Uses **modern target-scoped CMake** (`target_include_directories` / `target_link_libraries` with `PRIVATE` visibility) rather than global `include_directories()` or `link_libraries()`, keeping compiler flags and paths scoped strictly to `WiseVault`.

### Note on `vcpkg.json` & `dependencies.txt`
- [vcpkg.json](vcpkg.json) declares `"name": "wisevault"`, `"version-string": "1.0.0"`, and `"dependencies": []`. Because SQLite3 is not listed inside `vcpkg.json`, `find_package(SQLite3 REQUIRED)` expects SQLite3 to be installed on the system (e.g., `libsqlite3-dev` on Linux, MSYS2/vcpkg global install on Windows, or Xcode SDK on macOS).
- [dependencies.txt](dependencies.txt) states `"No external libraries"`, which is a holdover from an earlier stage; `CMakeLists.txt` explicitly requires `SQLite3`.

---

## 7. Building & Running

### Prerequisites
- A C++17-compliant compiler (`g++`, `clang++`, or MSVC)
- CMake `>= 3.16`
- SQLite3 development library (`libsqlite3-dev` on Debian/Ubuntu, `sqlite3` via Homebrew/vcpkg/MSYS2)

### Out-of-Source Build (CMake)
```bash
mkdir -p build
cmake -S . -B build
cmake --build build
```
Or using the helper script:
```bash
./build.sh
```
*(Why out-of-source? Keeping generated Makefiles, object files, and binaries inside `build/` keeps the source tree clean and easily resettable by deleting `build/`.)*

### Run
```bash
./build/WiseVault
# On Windows (depending on generator, e.g. MSVC/MinGW):
# .\build\WiseVault.exe  or  .\build\Debug\WiseVault.exe
```
Or via `./run.sh`.

### Default Admin Credentials
- **Username**: `admin`
- **Password**: `admin`

*(Seeded automatically on first launch by `Database::ensureAdminUser()`.)*

---

## 8. Dormant & Legacy Artifacts

During source inspection, a few files remain in the repository from earlier iterations or planned extensions:
1. **[include/Loan.hpp](include/Loan.hpp) / [src/Loan.cpp](src/Loan.cpp)**: Fully implemented domain class (`id`, `userId`, `amount`, `interestRate`, `status`) compiled into `WiseVault`, but not yet wired into `Database` tables or `BankSystem` menus.
2. **[third_party/json.hpp](third_party/json.hpp)**: Currently an empty `0`-byte file; not included anywhere.
3. **[data/users.txt](data/users.txt) & [data/accounts.txt](data/accounts.txt)**: Pipe-delimited flat files (`1|1|AC000001|SAVINGS|500.00`) from an earlier file-handling iteration prior to SQLite3 adoption; unused by the current binary.
4. **Build/Run Scripts**: `build.sh` / `run.sh` target POSIX shells and `./build/WiseVault`.
