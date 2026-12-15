# WiseVault — Architecture, OOP Design & Internals

This document details how Object-Oriented Programming (OOP) principles, C++17 memory management, pointers/references, SQLite3 C-API internals, cryptographic hashing (`PicoSHA2`), and defensive programming are implemented across the **WiseVault** codebase.

---

## Table of Contents

1. [Object-Oriented Programming (OOP) Implementation](#1-object-oriented-programming-oop-implementation)
   - [1.1 Encapsulation & Data Hiding](#11-encapsulation--data-hiding)
   - [1.2 Abstraction](#12-abstraction)
   - [1.3 Inheritance (Types & Subtypes)](#13-inheritance-types--subtypes)
   - [1.4 Polymorphism (Types & Subtypes)](#14-polymorphism-types--subtypes)
   - [1.5 Object Relationships (Composition & Association)](#15-object-relationships-composition--association)
   - [1.6 Special Member Functions & Const-Correctness](#16-special-member-functions--const-correctness)
2. [Pointers, References & Memory Management](#2-pointers-references--memory-management)
   - [2.1 Smart Pointers (`std::unique_ptr<Account>`)](#21-smart-pointers-stdunique_ptraccount)
   - [2.2 Raw C-API Pointers (`sqlite3*`, `sqlite3_stmt*`, `const char*`, `const uint8_t*`)](#22-raw-c-api-pointers-sqlite3-sqlite3_stmt-const-char-const-uint8_t)
   - [2.3 References (`const T&`, `T&`) vs. Pointers](#23-references-const-t-t-vs-pointers)
   - [2.4 Value-Semantics Nullable State (`std::optional<User>`)](#24-value-semantics-nullable-state-stdoptionaluser)
3. [SQLite3 Persistence Internals](#3-sqlite3-persistence-internals)
   - [3.1 Connection Lifecycle & RAII](#31-connection-lifecycle--raii)
   - [3.2 `sqlite3_exec` vs. `sqlite3_prepare_v2` Parameterized Queries](#32-sqlite3_exec-vs-sqlite3_prepare_v2-parameterized-queries)
   - [3.3 `SQLITE_TRANSIENT` Memory Lifetime](#33-sqlite_transient-memory-lifetime)
   - [3.4 NULL Handling (`sqlite3_bind_null` & `IFNULL`)](#34-null-handling-sqlite3_bind_null--ifnull)
   - [3.5 ACID Transactions & Defensive Rollbacks](#35-acid-transactions--defensive-rollbacks)
4. [Third-Party Libraries & Cryptography Internals](#4-third-party-libraries--cryptography-internals)
   - [4.1 PicoSHA2 (`third_party/picosha2.h`) — SHA-256 Mechanics](#41-picosha2-third_partypicosha2h--sha-256-mechanics)
   - [4.2 SQLite3 C Library Integration](#42-sqlite3-c-library-integration)
   - [4.3 Unused Third-Party Placeholder (`third_party/json.hpp`)](#43-unused-third-party-placeholder-third_partyjsonhpp)
5. [Input Validation & Defensive Programming](#5-input-validation--defensive-programming)
6. [Design Trade-Offs & Subtle Code Observations](#6-design-trade-offs--subtle-code-observations)

---

## 1. Object-Oriented Programming (OOP) Implementation

```mermaid
classDiagram
    class Application {
        -BankSystem system
        +run() void
    }

    class BankSystem {
        -Database db
        -optional~User~ currentUser
        +run() void
        -mainMenu() void
        -adminMenu() void
        -userMenu() void
        -pickUserAccount(unique_ptr~Account~& outAccount) bool
    }

    class Database {
        -sqlite3* db
        -string dbPath
        +Database(path)
        +~Database()
        +registerUser(...) bool
        +authenticate(...) bool
        +createAccount(...) bool
        +deposit(...) bool
        +withdraw(...) bool
        +transfer(...) bool
    }

    class User {
        -int id
        -string username
        -string passwordHash
        -string fullName
        -string role
        +getId() int
        +getUsername() const string&
        +getFullName() const string&
        +getRole() const string&
    }

    class Account {
        <<abstract>>
        #int accountId
        #int userId
        #string accountNumber
        #string accountType
        #double balance
        +~Account()
        +deposit(double amount) void
        +withdraw(double amount) bool
        +canWithdraw(double amount)* bool
    }

    class SavingsAccount {
        +SavingsAccount(...)
        +canWithdraw(double amount) bool
    }

    class CurrentAccount {
        -double overdraftLimit
        +CurrentAccount(..., double overdraftLimit = 5000.0)
        +canWithdraw(double amount) bool
        +getOverdraftLimit() double
    }

    class Transaction {
        -int id
        -string type
        -int fromAccountId
        -int toAccountId
        -double amount
        -string timestamp
    }

    class Loan {
        -int id
        -int userId
        -double amount
        -double interestRate
        -string status
    }

    Application *-- BankSystem : owns
    BankSystem *-- Database : owns
    BankSystem o-- User : currentUser
    User <|-- Account : inherits
    Account <|-- SavingsAccount : inherits
    Account <|-- CurrentAccount : inherits
    Database ..> Account : creates via factory
    Database ..> User : reads/writes
    Database ..> Transaction : logs/queries
```

### 1.1 Encapsulation & Data Hiding

Encapsulation bundles state and behavior while restricting direct external mutation through C++ access specifiers (`private`, `protected`, `public`):

1. **Strict `private` State with Controlled Accessors**:
   - [User](include/User.hpp), [Transaction](include/Transaction.hpp), [Loan](include/Loan.hpp), [Application](include/Application.hpp), [BankSystem](include/BankSystem.hpp), and [Database](include/Database.hpp) declare all member fields `private`.
   - `CurrentAccount` keeps `overdraftLimit` `private` ([include/Account.hpp#L47-L48](include/Account.hpp#L47-L48)), exposing only a read-only `getOverdraftLimit() const` getter so callers cannot bypass the overdraft policy at runtime.
2. **Tiered `protected` State for Derived Domain Classes**:
   - `Account` declares `accountId`, `userId`, `accountNumber`, `accountType`, and `balance` as `protected` ([include/Account.hpp#L8-L13](include/Account.hpp#L8-L13)). This lets `SavingsAccount::canWithdraw` and `CurrentAccount::canWithdraw` inspect `balance` directly while keeping `balance` hidden from external code (`BankSystem`, `Database`, `main`).
3. **Invariant Enforcement Inside Methods**:
   - `Account::deposit(double amount)` ignores non-positive amounts (`if (amount > 0) balance += amount;`, [src/Account.cpp#L31-L33](src/Account.cpp#L31-L33)).
   - `Account::withdraw(double amount)` gates balance mutation through `canWithdraw(amount)` ([src/Account.cpp#L35-L39](src/Account.cpp#L35-L39)).
   - `BankSystem` and `Database` separate `private` internal helpers (`readInt`, `mainMenu`, `exec`, `prepare`, `sha256Hex`, `insertTransaction`) from their minimal `public` APIs.

### 1.2 Abstraction

Abstraction exposes *what* a component does while hiding *how* it works:

1. **Abstract Base Class (Interface + Partial Implementation)**:
   - `Account` declares a **pure virtual function**: `virtual bool canWithdraw(double amount) const = 0;` ([include/Account.hpp#L37](include/Account.hpp#L37)).
   - Because at least one member function is pure virtual (`= 0`), `Account` cannot be instantiated directly. Any concrete account type **must** implement `canWithdraw`.
2. **Header / Implementation Decoupling**:
   - `Application.hpp` hides `BankSystem` internals behind `void run();`.
   - `Database.hpp` abstracts SQLite C-API handles (`sqlite3*`), SQL syntax, prepared statement lifecycles, and SHA-256 hashing behind domain-level operations (`registerUser`, `authenticate`, `transfer`). Callers in `BankSystem.cpp` write zero SQL.

### 1.3 Inheritance (Types & Subtypes)

| Inheritance Type | Implemented? | Where in Codebase | Technical Details |
| :--- | :---: | :--- | :--- |
| **Single Inheritance** | Yes | `class Account : public User` ([include/Account.hpp#L7](include/Account.hpp#L7)) | `Account` inherits `User`'s identity fields (`username`, `fullName`, `role`, `id`, `passwordHash`) and accessors (`getUsername()`, `getFullName()`). |
| **Hierarchical Inheritance** | Yes | `SavingsAccount : public Account` & `CurrentAccount : public Account` ([include/Account.hpp#L40-L54](include/Account.hpp#L40-L54)) | Two specialized classes branch from one common base (`Account`), sharing common fields/methods (`deposit`, `getBalance`, `getAccountNumber`) while specializing withdrawal rules. |
| **Multilevel Inheritance** | Yes | `User` -> `Account` -> `SavingsAccount` / `CurrentAccount` | 3-level hierarchy. Demonstrated in `BankSystem::adminViewAccounts()` ([src/BankSystem.cpp#L177-L178](src/BankSystem.cpp#L177-L178)), where an `Account` pointer invokes `a->getUsername()` and `a->getFullName()` inherited from grandparent `User`. |
| **Public Access Inheritance** | Yes | `: public User`, `: public Account` | Preserves base `public` methods as `public` and `protected` members as `protected` in derived classes, enabling polymorphic `Account*` / `std::unique_ptr<Account>` upcasting. |
| **Multiple / Hybrid Inheritance** | No | — | Intentionally absent; avoids the diamond ambiguity problem and virtual-base-class pointer indirection overhead. |

#### Constructor Chaining & Virtual Destruction
- **Base-to-Derived Construction Order**: Constructing `CurrentAccount` calls `User::User()` (default constructor), then `Account::Account(...)` (which initializes `accountId=0`, `balance=0.0`, and calls `setUsername`, `setFullName`, `setRole("USER")`), and finally `CurrentAccount::CurrentAccount(...)` (which initializes `overdraftLimit`).
- **Virtual Destructor**: `virtual ~Account() = default;` ([include/Account.hpp#L18](include/Account.hpp#L18)) ensures that deleting a `SavingsAccount` or `CurrentAccount` through a base `Account*` (managed by `std::unique_ptr<Account>`) invokes the derived destructor first, followed by `~Account()` and `~User()`. Without `virtual`, deleting a derived instance via a base pointer is **undefined behavior** in C++.

### 1.4 Polymorphism (Types & Subtypes)

C++ supports two major categories of polymorphism, both utilized in WiseVault:

#### A. Compile-Time (Static) Polymorphism
Resolved entirely by the compiler before execution (zero runtime dispatch overhead):
1. **Constructor Overloading**:
   - `User()` and `User(int id, const std::string& username, ...)` ([include/User.hpp#L15-L16](include/User.hpp#L15-L16)).
   - `Loan()` and `Loan(int id, int userId, ...)` ([include/Loan.hpp#L15-L16](include/Loan.hpp#L15-L16)).
2. **Default Function Arguments**:
   - `Database(const std::string& path = "data/bank.db");` ([include/Database.hpp#L37](include/Database.hpp#L37)) — allows `BankSystem` to construct `db()` with the default path or tests/callers to pass a custom path.
   - `CurrentAccount(..., double overdraftLimit = 5000.0);` ([include/Account.hpp#L51](include/Account.hpp#L51)).
3. **Parametric Polymorphism (Templates)**:
   - Standard Library templates parameterized at compile time: `std::vector<std::unique_ptr<Account>>`, `std::vector<User>`, `std::vector<Transaction>`, `std::optional<User>`, and `std::make_unique<SavingsAccount>(...)` / `std::make_unique<CurrentAccount>(...)`.
4. **Operator Overloading**: Not overloaded on custom domain classes (and copy assignment on `Database` is explicitly `= delete`).

#### B. Run-Time (Dynamic) Polymorphism
Resolved at runtime via the **vtable (virtual method table)** and **vptr (virtual pointer)** hidden inside each polymorphic object:
1. **Virtual Method Dispatch (`canWithdraw`)**:
   - Base contract: `virtual bool canWithdraw(double amount) const = 0;` ([include/Account.hpp#L37](include/Account.hpp#L37)).
   - `SavingsAccount::canWithdraw` ([src/Account.cpp#L44-L47](src/Account.cpp#L44-L47)):
     ```cpp
     if (amount <= 0) return false;
     return amount <= balance; // Strict non-negative balance
     ```
   - `CurrentAccount::canWithdraw` ([src/Account.cpp#L53-L56](src/Account.cpp#L53-L56)):
     ```cpp
     if (amount <= 0) return false;
     return (balance - amount) >= (-overdraftLimit); // Allows down to -5000.0
     ```
2. **Factory Pattern + Dynamic Dispatch in Action**:
   - `makeAccountObject(...)` ([src/Database.cpp#L225-L231](src/Database.cpp#L225-L231)) inspects the database `account_type` string (`"SAVINGS"` vs. `"CURRENT"`) and returns a `std::unique_ptr<Account>` pointing to the appropriate concrete subclass.
   - Inside `Database::withdraw` ([src/Database.cpp#L424](src/Database.cpp#L424)) and `Database::transfer` ([src/Database.cpp#L487](src/Database.cpp#L487)), `acc->canWithdraw(amount)` and `fromAcc->canWithdraw(amount)` dispatch dynamically through the `Account` vptr without any `if/else` or `dynamic_cast` type-checking in the transaction engine.
3. **`override` Specifier**:
   - Both derived classes mark `canWithdraw(double amount) const override`, instructing the compiler to verify an exact signature match (including `const`-qualification) with `Account::canWithdraw`.

### 1.5 Object Relationships (Composition & Association)

- **Composition (Strong "Owns-A" / Shared Lifetime)**:
  - `Application` contains `BankSystem system;` by value ([include/Application.hpp#L8](include/Application.hpp#L8)).
  - `BankSystem` contains `Database db;` by value ([include/BankSystem.hpp#L9](include/BankSystem.hpp#L9)). When `Application` is destroyed at program exit, `BankSystem` and `Database` are deterministically destroyed in reverse construction order (`~Database()` closes SQLite).
- **Association (Logical Reference via ID)**:
  - `Account` stores `int userId` referencing `users.id`.
  - `Transaction` stores `int fromAccountId` and `int toAccountId` referencing `accounts.id`.
  - `Loan` stores `int userId` referencing `users.id`.

### 1.6 Special Member Functions & Const-Correctness

- **Non-Copyable Resource Ownership (`= delete`)**:
  ```cpp
  Database(const Database&) = delete;
  Database& operator=(const Database&) = delete;
  ```
  ([include/Database.hpp#L40-L41](include/Database.hpp#L40-L41)). Because `Database` owns a raw C handle (`sqlite3* db`), copying a `Database` object with compiler-generated shallow copy would duplicate the `sqlite3*` pointer, causing a **double-close** (`sqlite3_close` called twice on the same pointer) when both copies go out of scope. Deleting copy operations enforces unique ownership at compile time.
- **`const`-Correctness**:
  - Read-only domain getters (`getBalance() const`, `canWithdraw(double) const`) and read-only queries (`authenticate(...) const`, `getAccountsForUser(...) const`, `getAllUsers() const`) are marked `const`, allowing safe iteration via `for (const auto& u : users)` and `for (const auto& a : accs)` in `BankSystem.cpp`.

---

## 2. Pointers, References & Memory Management

### 2.1 Smart Pointers (`std::unique_ptr<Account>`)

Polymorphic account objects are managed exclusively with `std::unique_ptr<Account>` across `Database` and `BankSystem`:

- **Factory creation**: `std::make_unique<SavingsAccount>(...)` / `std::make_unique<CurrentAccount>(...)` ([src/Database.cpp#L229-L230](src/Database.cpp#L229-L230)).
- **Collections**: `std::vector<std::unique_ptr<Account>>` returned by `getAccountsForUser` and `getAllAccounts`.
- **Single-object out-parameters**: `bool getAccountByNumber(..., std::unique_ptr<Account>& out)` and `bool pickUserAccount(std::unique_ptr<Account>& outAccount)`.

#### Why `std::unique_ptr<Account>` Is Used Instead of Alternatives:
1. **Why not store `Account` by value (`std::vector<Account>`)?**
   - Impossible in C++ because `Account` is an **abstract class** (cannot be instantiated), and even for concrete base classes, storing derived objects by value in a base container causes **object slicing** (stripping `CurrentAccount::overdraftLimit` and replacing the vtable with the base class vtable).
2. **Why not raw `Account*` pointers?**
   - Methods like `Database::withdraw` and `Database::transfer` have multiple early-return failure paths (`ROLLBACK; return false;`). Raw pointers would require manual `delete acc;` before every `return`, making memory leaks likely during refactoring. `std::unique_ptr` guarantees **RAII** (automatic `delete` on every scope exit).
3. **Why `std::unique_ptr` over `std::shared_ptr`?**
   - Every retrieved `Account` snapshot has a single clear owner (`Database::withdraw` locally, or `BankSystem` during a menu action). `std::unique_ptr` has **zero memory/atomic reference-counting overhead** compared to `std::shared_ptr`'s control block.
4. **Move Semantics (`std::move`)**:
   - Because `std::unique_ptr` cannot be copied, ownership is explicitly transferred using `std::move`:
     - `out.push_back(std::move(a));` ([src/Database.cpp#L260](src/Database.cpp#L260))
     - `outAccount = std::move(accs[idx - 1]);` ([src/BankSystem.cpp#L264](src/BankSystem.cpp#L264)) — transfers the chosen element out of the temporary vector `accs`, leaving `accs[idx - 1]` as `nullptr`; when `accs` goes out of scope at function return, all *unselected* accounts are automatically freed while the selected account survives in `outAccount`.

### 2.2 Raw C-API Pointers (`sqlite3*`, `sqlite3_stmt*`, `const char*`, `const uint8_t*`)

Raw pointers appear only at **C-library / low-level byte-buffer boundaries** where C++ smart pointers are not directly accepted by C signatures:

| Pointer | Location | Purpose & Safety Mechanism |
| :--- | :--- | :--- |
| `sqlite3* db` | `Database` private member ([include/Database.hpp#L14](include/Database.hpp#L14)) | Initialized to `nullptr`, opened in `Database::Database`, closed in `Database::~Database` (`if (db) sqlite3_close(db);`), protected by deleted copy constructor/assignment. |
| `sqlite3_stmt* stmt` & `sqlite3_stmt** stmt` | `Database::prepare` & query methods ([include/Database.hpp#L19](include/Database.hpp#L19)) | `prepare` takes `sqlite3_stmt**` (pointer-to-pointer) as an out-parameter so `sqlite3_prepare_v2` can write the compiled statement address back to the caller's local `stmt` pointer. Every path calls `sqlite3_finalize(stmt)` before returning. |
| `const char*` | `sqlite3_column_text(...)` ([src/Database.cpp#L151-L154](src/Database.cpp#L151-L154)) | `sqlite3_column_text` returns `const unsigned char*` pointing to SQLite's internal buffer, which becomes invalid on the next `sqlite3_step` or `sqlite3_finalize`. WiseVault casts to `(const char*)` and immediately copies into a `std::string` before finalizing `stmt`. |
| `const uint8_t* p` | `picosha2::detail::read_u32_be` ([third_party/picosha2.h#L53](third_party/picosha2.h#L53)) | Non-owning read-only byte pointer (`&msg[offset + i * 4]`) used to assemble big-endian 32-bit words without intermediate vector copies. |

### 2.3 References (`const T&`, `T&`) vs. Pointers

- **`const std::string&` Parameters & Getters**: Used throughout `User`, `Account`, `Transaction`, `Loan`, `Database`, and `BankSystem` to avoid unnecessary string heap copies. Returning `const std::string&` from getters (`getUsername()`, `getAccountNumber()`) returns a direct alias to the member string (zero copy).
- **Mutable Lvalue Out-References (`T&`)**:
  - `std::string& err`, `User& outUser`, `std::string& outAccountNumber`, `std::unique_ptr<Account>& outAccount`.
  - Pattern: Methods return `bool` (`true` = success, `false` = failure) and populate output data or human-readable errors via non-null reference parameters, avoiding C++ exception throwing/catching overhead for expected business errors (e.g., `"Insufficient funds"`, `"Invalid login"`).

### 2.4 Value-Semantics Nullable State (`std::optional<User>`)

`BankSystem::currentUser` ([include/BankSystem.hpp#L10](include/BankSystem.hpp#L10)) uses C++17 `std::optional<User>` instead of a raw `User*`:
- **Logged out**: `std::nullopt` (no heap allocation, zero risk of null-pointer dereference or leak).
- **Logged in**: `currentUser = u;` ([src/BankSystem.cpp#L84](src/BankSystem.cpp#L84)), checked via `currentUser.has_value()`, accessed via `currentUser->getRole()`, and cleared on logout via `currentUser.reset()` ([src/BankSystem.cpp#L89](src/BankSystem.cpp#L89)).

---

## 3. SQLite3 Persistence Internals

### 3.1 Connection Lifecycle & RAII

`Database` wraps the SQLite3 connection handle (`sqlite3* db`) using **RAII (Resource Acquisition Is Initialization)**:
1. **Acquire**: `Database::Database(const std::string& path)` calls `sqlite3_open(dbPath.c_str(), &db)`, then runs `ensureTables()` and `ensureAdminUser()`.
2. **Release**: `Database::~Database()` checks `if (db) sqlite3_close(db);`. Even if an early return occurs in `BankSystem`, the database connection is always cleanly flushed and closed when `BankSystem` goes out of scope.

### 3.2 `sqlite3_exec` vs. `sqlite3_prepare_v2` Parameterized Queries

`Database` uses two distinct SQLite execution mechanisms:

1. **Direct Execution (`Database::exec`)**:
   ```cpp
   sqlite3_exec(db, sql.c_str(), nullptr, nullptr, nullptr) == SQLITE_OK;
   ```
   Used strictly for **static, non-user-supplied SQL**:
   - DDL schema setup (`CREATE TABLE IF NOT EXISTS ...`)
   - Transaction boundaries (`BEGIN TRANSACTION;`, `COMMIT;`, `ROLLBACK;`)
   - Fixed admin role promotion (`UPDATE users SET role='ADMIN' WHERE username='admin';`)

2. **Prepared Statements (`Database::prepare`)**:
   ```cpp
   sqlite3_prepare_v2(db, sql.c_str(), -1, stmt, nullptr) == SQLITE_OK;
   ```
   All **16 dynamic SQL queries** in `Database.cpp` use `sqlite3_prepare_v2` (and all 13 queries that accept arguments bind parameters via `sqlite3_bind_*` instead of string concatenation):
   - **SQL Injection Immunity**: Placeholders (`?`) separate SQL syntax compilation from data values. User input containing `' OR '1'='1` or `; DROP TABLE users;` is treated strictly as literal text/numeric parameter data, never executable SQL.
   - **Lifecycle per query**:
     1. `prepare(sql, &stmt)` — compiles SQL into SQLite bytecode.
     2. `sqlite3_bind_int` / `sqlite3_bind_double` / `sqlite3_bind_text` / `sqlite3_bind_null` — binds 1-based parameter indices (`1, 2, ...`).
     3. `sqlite3_step(stmt)` — executes until `SQLITE_ROW` (for `SELECT` rows) or `SQLITE_DONE` (for `INSERT`/`UPDATE`/end of `SELECT`).
     4. `sqlite3_column_int` / `sqlite3_column_double` / `sqlite3_column_text` — reads 0-based result columns.
     5. `sqlite3_finalize(stmt)` — frees the prepared statement memory and releases read locks.

### 3.3 `SQLITE_TRANSIENT` Memory Lifetime

Every `sqlite3_bind_text` call passes `SQLITE_TRANSIENT` as its destructor argument (e.g., [src/Database.cpp#L113-L116](src/Database.cpp#L113-L116)):
- `SQLITE_TRANSIENT` tells SQLite to **make its own private copy** of the string bytes immediately during `sqlite3_bind_text`.
- `SQLITE_STATIC` would assume the pointer stays valid until `sqlite3_finalize` — unsafe if a temporary `std::string` (like `sha256Hex(...)` or a local string) were mutated or destroyed beforehand. Using `SQLITE_TRANSIENT` eliminates dangling-pointer risks in C-API bindings.

### 3.4 NULL Handling (`sqlite3_bind_null` & `IFNULL`)

In `Database::insertTransaction` ([src/Database.cpp#L353-L357](src/Database.cpp#L353-L357)):
- `0` acts as a sentinel for "no account on this side of the transaction":
  - `DEPOSIT` passes `fromAccountId = 0` -> bound as SQL `NULL` via `sqlite3_bind_null(stmt, 2)`.
  - `WITHDRAW` passes `toAccountId = 0` -> bound as SQL `NULL` via `sqlite3_bind_null(stmt, 3)`.
- On read-back in `getTransactionsForAccount` ([src/Database.cpp#L543](src/Database.cpp#L543)), `IFNULL(from_account_id, 0)` and `IFNULL(to_account_id, 0)` translate `NULL` back to `0` so `sqlite3_column_int` returns deterministic integers.

### 3.5 ACID Transactions & Defensive Rollbacks

`Database::deposit`, `Database::withdraw`, and `Database::transfer` execute multiple SQL statements inside explicit **ACID** transaction blocks:

- **Why a transaction is critical in `transfer` ([src/Database.cpp#L461-L536](src/Database.cpp#L461-L536))**:
  A transfer performs 5 steps: verify source account -> verify destination account & prevent self-transfer -> verify `fromAcc->canWithdraw(amount)` -> debit `fromAcc` -> credit `toAcc` -> insert `TRANSFER` ledger row.
- If the destination credit fails or the transaction audit insert fails *after* debiting the source account, `exec("ROLLBACK;")` reverts the source debit so money is never lost or duplicated (**Atomicity** & **Consistency**).
- `exec("COMMIT;")` runs only after all balance updates and the audit log succeed (**Durability**).

---

## 4. Third-Party Libraries & Cryptography Internals

### 4.1 PicoSHA2 (`third_party/picosha2.h`) — SHA-256 Mechanics

**PicoSHA2** ([third_party/picosha2.h](third_party/picosha2.h), 145 lines) is a self-contained, header-only C++ implementation of the **FIPS 180-4 SHA-256** cryptographic hash function under `namespace picosha2`.

#### How `picosha2::hash256_hex_string(const std::string& input)` Works Step-by-Step:
1. **Constants & Initial State**:
   - Initializes 8 32-bit state words `h[0..7]` (`0x6a09e667u` ... `0x5be0cd19u`) and 64 round constants `k[0..63]` (`0x428a2f98u` ... `0xc67178f2u`).
2. **FIPS 180-4 Message Padding**:
   - Copies input bytes into `std::vector<uint8_t> msg` (`msg.reserve(input.size() + 72)` to avoid reallocations).
   - Computes `bitLen = msg.size() * 8ULL`.
   - Appends `0x80` (a `1` bit followed by seven `0` bits), then pads with `0x00` bytes until `(msg.size() % 64) == 56` (leaving 8 bytes).
   - Appends the 64-bit big-endian `bitLen` via `detail::append_u64_be`, making `msg.size()` an exact multiple of 64 bytes (512 bits).
3. **512-bit Block Compression Loop**:
   - Splits `msg` into 64-byte chunks.
   - Reads the first 16 big-endian 32-bit words `w[0..15]` (`detail::read_u32_be`), then expands into 64 words `w[16..63]` using bitwise rotation (`rotr`) and shift helpers `small_sigma0` and `small_sigma1`.
   - Executes 64 compression rounds updating working registers `a..hh` with `big_sigma0`, `big_sigma1`, `ch` (choice), `maj` (majority), `k[i]`, and `w[i]`, adding the result back to `h[0..7]` modulo $2^{32}$.
4. **Hex Encoding**:
   - Formats the final 8 `uint32_t` words into a 64-character zero-padded lowercase hexadecimal string using `std::ostringstream` (`std::hex`, `std::setw(8)`, `std::setfill('0')`).

#### How WiseVault Integrates It:
- Wrapped in `Database::sha256Hex(const std::string& s)` ([src/Database.cpp#L38-L40](src/Database.cpp#L38-L40)).
- **On Registration** (`Database::registerUser`, line 111): Hashes `plainPassword` once and stores the 64-char hex digest in `users.password_hash`. Plaintext passwords are never written to disk.
- **On Login** (`Database::authenticate`, line 158): Hashes the incoming `plainPassword` and compares `inputHash != hash` against the database record.

### 4.2 SQLite3 C Library Integration

- Linked dynamically/statically at build time via `find_package(SQLite3 REQUIRED)` and `target_link_libraries(WiseVault PRIVATE SQLite::SQLite3)` in [CMakeLists.txt](CMakeLists.txt).
- Accessed via `<sqlite3.h>` exclusively inside `Database.hpp` / `Database.cpp`, isolating the C API from the rest of the C++ codebase.

### 4.3 Unused Third-Party Placeholder (`third_party/json.hpp`)

- [third_party/json.hpp](third_party/json.hpp) exists as a `0`-byte empty file and is not `#include`d anywhere in the project.

---

## 5. Input Validation & Defensive Programming

`BankSystem` protects the CLI loop against malformed input, stream corruption, and invalid business inputs:

1. **Stream-Error Recovery (`readInt`, `readDouble` — [src/BankSystem.cpp#L8-L34](src/BankSystem.cpp#L8-L34))**:
   - When non-numeric characters are entered into `std::cin >> x`, `std::cin` enters a `fail` state; without recovery, subsequent reads fail immediately and create an infinite loop.
   - WiseVault calls `std::cin.clear()` (clears error flags) followed by `std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n')` (flushes the remaining malformed line up to newline) and re-prompts until `x` is within `[minVal, maxVal]` (or `>= minVal` for `double`).
2. **Non-Empty String Guard (`readLine` — [src/BankSystem.cpp#L36-L46](src/BankSystem.cpp#L36-L46))**:
   - Loops with `std::getline(std::cin, s)` while `s.empty()`, preventing empty usernames, passwords, full names, or target account numbers.
3. **Safe `std::toupper` Cast (`toUpper` — [src/BankSystem.cpp#L48-L51](src/BankSystem.cpp#L48-L51))**:
   - Casts `char` to `(unsigned char)c` before passing to `std::toupper`, avoiding undefined behavior on negative signed `char` values.
4. **Cross-Platform Timestamp Generation (`Database::nowDateTime` — [src/Database.cpp#L25-L36](src/Database.cpp#L25-L36))**:
   - Uses `#if defined(_WIN32)` to call thread-safe `localtime_s(&tm, &t)` on Windows and `std::localtime(&t)` on POSIX platforms.
5. **Financial & Business Guards**:
   - `amount <= 0` rejected in `Database::deposit`, `withdraw`, `transfer`, and `Account::deposit`, `SavingsAccount::canWithdraw`, `CurrentAccount::canWithdraw`.
   - Self-transfer blocked (`toAcc->getAccountId() == fromAcc->getAccountId()` in [src/Database.cpp#L481-L485](src/Database.cpp#L481-L485)).
   - Unauthenticated account opening blocked (`if (!currentUser.has_value())` in [src/BankSystem.cpp#L224](src/BankSystem.cpp#L224)).

---

## 6. Design Trade-Offs & Subtle Code Observations

Understanding the current codebase's design boundaries highlights clear engineering trade-offs and natural next improvements:

1. **`Account : public User` Inheritance vs. Composition**:
   - Currently `Account` publicly inherits from `User` (`Account` *is-a* `User`), which lets `adminViewAccounts()` call `a->getUsername()` directly on an `Account` object.
   - *Trade-off*: Conceptually, an account *belongs to* a user (`HAS-A` / association) rather than *being* a user, and `Account::Account(...)` leaves `User::id` (`0`) separate from `Account::userId` while hardcoding `setRole("USER")`. Using composition (`User owner;` or an owner summary struct inside `Account`) would model the domain more cleanly if users later hold multiple roles or profile fields.
2. **Post-Registration Flow (`BankSystem::registerUser` — [src/BankSystem.cpp#L92-L106](src/BankSystem.cpp#L92-L106))**:
   - After `db.registerUser(...)` succeeds, `registerUser()` prints `"Create first account"` and calls `userOpenAccount()`. However, `currentUser` is not populated during registration, so `userOpenAccount()` hits `if (!currentUser.has_value())` and prints `"Login required"`. Populating `currentUser` via `db.authenticate(...)` right after registration would allow immediate account creation.
3. **Unsalted SHA-256 vs. Salted Key-Derivation**:
   - `Database::sha256Hex` computes an unsalted SHA-256 digest. Identical passwords across two users produce identical `password_hash` values, making precomputed rainbow-table attacks feasible if `bank.db` leaks. Production systems add a unique per-user cryptographic salt and a slow KDF (Argon2id, bcrypt, or PBKDF2).
4. **SQLite Foreign Key Enforcement**:
   - `accounts` declares `FOREIGN KEY(user_id) REFERENCES users(id)`, and `Database::ensureTables()` does not execute `PRAGMA foreign_keys = ON;`. In SQLite, foreign key constraints are parsed but **not enforced** at runtime unless `PRAGMA foreign_keys = ON;` is executed per connection.
5. **Sequential Account Number Generation (`MAX(id) + 1`)**:
   - `Database::getNextAccountId()` queries `SELECT IFNULL(MAX(id), 0) + 1 FROM accounts;` before inserting. Under single-user CLI execution this produces `AC000001`, `AC000002`, etc., cleanly; under concurrent multi-process writers or after row deletions (`AUTOINCREMENT` vs `MAX(id)`), two connections could compute the same `nextId` and hit the `UNIQUE` constraint on `account_number`. Using `BEGIN IMMEDIATE` or generating the number from `sqlite3_last_insert_rowid()` inside a transaction would eliminate that race.
6. **Header/Source Consistency in `Transaction` & Unused `Loan` Module**:
   - [src/Transaction.cpp#L3-L4](src/Transaction.cpp#L3-L4) defines a default constructor `Transaction::Transaction()` that is not declared in [include/Transaction.hpp](include/Transaction.hpp) (though `Database` always uses the parameterized constructor via `out.emplace_back(...)`, so compilation succeeds cleanly).
   - [include/Loan.hpp](include/Loan.hpp) and [src/Loan.cpp](src/Loan.cpp) are compiled into the binary but not yet connected to `Database` or `BankSystem`.
7. **Numeric Input Trailing Characters**:
   - `std::cin >> x` in `readInt` / `readDouble` succeeds on prefixes like `"10abc"` (parsing `10` and discarding `"abc"` via `cin.ignore`). Reading a full line and parsing with `std::stoi` / `std::stod` (checking `pos == str.size()`) would reject mixed alphanumeric input strictly.
