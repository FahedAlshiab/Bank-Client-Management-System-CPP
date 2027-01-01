# Bank Management System (C++)

![Language](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![IDE](https://img.shields.io/badge/IDE-Visual_Studio_2026-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
[![Course 07](https://img.shields.io/badge/Course_07-Algorithms_Level_3-4B5563?style=for-the-badge)](https://github.com/FahedAlshiab/07-Algorithms-Problem-Solving-Level-3)
[![Course 08](https://img.shields.io/badge/Course_08-Algorithms_Level_4-4B5563?style=for-the-badge)](https://github.com/FahedAlshiab/08-Algorithms-Problem-Solving-Level-4)

A console-based Bank Management System built in C++ as the capstone project for [Course 07: Algorithms & Problem Solving Level 3](https://github.com/FahedAlshiab/07-Algorithms-Problem-Solving-Level-3) and [Course 08: Algorithms & Problem Solving Level 4](https://github.com/FahedAlshiab/08-Algorithms-Problem-Solving-Level-4). It implements a menu-driven client administration, financial transactions, and user authentication suite backed by flat-file persistence (`Clients.txt` and `Users.txt`), consolidating custom string tokenization, record serialization, full CRUD operations, balance management, and bitwise role-based access control into a unified application.

---

## Core Features

### Main Menu

| Option | Feature | Description |
| :---: | :--- | :--- |
| **[1]** | **Show Client List** | Renders all persisted records in a formatted console table with total client count. |
| **[2]** | **Add New Client** | Validates account number uniqueness before appending new records to `Clients.txt`. |
| **[3]** | **Delete Client** | Confirms `[Y/N]`, flags the record (`MarkForDelete`), and rewrites the file. |
| **[4]** | **Update Client Info** | Previews current details, confirms `[Y/N]`, and persists updated fields. |
| **[5]** | **Find Client** | Searches by `AccountNumber` and displays the client details card. |
| **[6]** | **Transactions** | Opens the financial transactions sub-menu (`Deposit`, `Withdraw`, `Total Balances`). |
| **[7]** | **Manage Users** | Opens the user administration sub-menu (requires `pManageUsers` or `-1` access). |
| **[8]** | **Logout** | Ends the current user session and returns cleanly to the Login Screen. |

### Transactions Menu (`[6]`)

| Option | Feature | Description |
| :---: | :--- | :--- |
| **[1]** | **Deposit** | Validates positive deposit amounts, confirms `[Y/N]`, and increments `AccountBalance` in `Clients.txt`. |
| **[2]** | **Withdraw** | Enforces overdraft limits (`Amount <= AccountBalance`), confirms `[Y/N]`, and deducts from balance. |
| **[3]** | **Total Balances** | Renders a condensed account balance table and computes aggregate funds across all clients. |
| **[4]** | **Main Menu** | Returns control cleanly to the primary navigation loop. |

### Manage Users Menu (`[7]`)

| Option | Feature | Description |
| :---: | :--- | :--- |
| **[1]** | **List Users** | Displays all registered system users, passwords, and assigned permission bitmasks. |
| **[2]** | **Add New User** | Checks username uniqueness, sets bitwise permissions interactively, and appends to `Users.txt`. |
| **[3]** | **Delete User** | Blocks deletion of the default `Admin` account; confirms `[Y/N]` before removing others. |
| **[4]** | **Update User** | Updates password and permission bitmask for an existing user in `Users.txt`. |
| **[5]** | **Find User** | Searches by `UserName` and displays the user details card. |
| **[6]** | **Main Menu** | Returns control cleanly to the primary navigation loop. |

### Authentication & Bitwise Permissions

The application starts at the **Login Screen**, authenticating credentials against `Users.txt` and storing the active session in a global `CurrentUser` record. Protected screens verify access via bitwise AND (`(Permission & CurrentUser.Permissions) == Permission`).

| Value | Enum Flag | Access Granted |
| :---: | :--- | :--- |
| **-1** | `eAll` | Full Admin access to all system features |
| **1** | `pListClients` | Show Client List |
| **2** | `pAddNewClient` | Add New Client |
| **4** | `pDeleteClient` | Delete Client |
| **8** | `pUpdateClients` | Update Client Info |
| **16** | `pFindClient` | Find Client |
| **32** | `pTransactions` | Transactions Menu |
| **64** | `pManageUsers` | Manage Users Menu |

---

## Live Demo

<details>
<summary><strong>[1] &amp; [5] Show Client List &amp; Search</strong></summary>
<br>

https://github.com/user-attachments/assets/272b8ba1-f113-45a7-9476-2d61970104c0

</details>

<details>
<summary><strong>[2], [3] &amp; [4] Client CRUD Operations (Add, Update &amp; Delete)</strong></summary>
<br>

https://github.com/user-attachments/assets/4e823d9f-f6f2-4db8-8e31-6e83b019dcc5

</details>

<details>
<summary><strong>[6] Transactions Module (Legacy Exit Clip)</strong></summary>
<br>

https://github.com/user-attachments/assets/822618ea-318d-4598-afa1-1f46282555d9

</details>

<details>
<summary><strong>Permissions (Bitwise Auth Demo)</strong></summary>
<br>

Admin creates **Zaid** with `pTransactions` (`32`), logs out (`[8]`), logs in as `Zaid`, hits **Access Denied** on restricted options, and still accesses **Transactions** (`[6]`).

https://github.com/user-attachments/assets/2fb03a7e-c4f0-4e8b-85fe-6bfa7cb388e7

</details>

---

## System Architecture & Data Flow

Client and user entities are modeled via `struct sClient` and `struct stUser`, and persisted in flat text files using a custom `#//#` field delimiter:

**Clients (`Clients.txt`):**
```text
AccountNumber#//#PinCode#//#Name#//#Phone#//#AccountBalance
A101#//#1234#//#Fahed Alshiab#//#0791234567#//#12500.500000

```
**Users (`Users.txt`):**
```text
UserName#//#Password#//#Permissions
Admin#//#1234#//#-1
User1#//#5678#//#5
