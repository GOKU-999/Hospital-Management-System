<!-- ═══════════════════════════════════════════════════════ -->
<!--                 HOSPITAL MANAGEMENT SYSTEM             -->
<!-- ═══════════════════════════════════════════════════════ -->

<div align="center">

<img src="https://img.shields.io/badge/JAVA-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/ARCHITECTURE-MVC-00BFA6?style=for-the-badge" />
<img src="https://img.shields.io/badge/PROJECT-EDUCATIONAL-536DFE?style=for-the-badge" />

<br/><br/>

# 🏥 HOSPITAL MANAGEMENT SYSTEM

### `CARE • CONNECT • MANAGE`

**A Core Java MVC-based Hospital Management Application**

A clean, modular and menu-driven application designed to simplify basic hospital record management using Object-Oriented Programming and the Repository Design Pattern.

<br/>

[🚀 View Repository](https://github.com/GOKU-999/Hospital-Management-System) · [💻 Source Code](https://github.com/GOKU-999/Hospital-Management-System/tree/main/src) · [👨‍💻 Developer](https://github.com/GOKU-999)

<br/>

</div>

---

## ◈ 01 — Project Overview

> **Bringing structure to hospital record management through Java.**

The Hospital Management System is a console-based Java application that provides basic operations for managing patient and doctor records.

Built with a modular MVC architecture, the project focuses on clean code organization, reusable components, data validation and exception handling.

<table>
<tr>
<td align="center" width="33%">
<h3>👨‍⚕️</h3>
<b>Patient Management</b>
<br/>Patient record operations
</td>
<td align="center" width="33%">
<h3>🩺</h3>
<b>Doctor Management</b>
<br/>Doctor record operations
</td>
<td align="center" width="33%">
<h3>⚙️</h3>
<b>Modular Architecture</b>
<br/>Organized Java packages
</td>
</tr>
</table>

## ◈ 02 — Technology Stack

| Technology | Purpose |
|:---|:---|
| ☕ Java 17+ | Core programming language |
| 🧩 OOP | Object-oriented design |
| 🏗️ MVC | Application architecture |
| 📦 Generics | Reusable repository operations |
| 🗂️ LinkedHashMap | In-memory record storage |
| ⚠️ Custom Exceptions | Application error handling |
| 🛠️ Git & GitHub | Version control |

## ◈ 03 — Core Features

### 🧑‍🤝‍🧑 Patient Management

- ➕ Register new patients
- 📋 Display patient records
- 🔍 Search patients by ID
- ✏️ Update patient information
- 🗑️ Delete patient records

### 🩺 Doctor Management

- ➕ Register new doctors
- 📋 Display doctor records
- 🔍 Search doctors by ID
- ✏️ Update doctor information
- 🗑️ Delete doctor records

### 🛡️ Validation & Error Handling

- Validate required fields.
- Check patient age and phone number.
- Validate blood group.
- Prevent duplicate record IDs.
- Handle missing records using custom exceptions.

## ◈ 04 — System Architecture

The application follows the **Model-View-Controller (MVC)** architectural pattern with a Repository layer for data operations.

```mermaid
flowchart TD
    A["👤 USER"] --> B["🖥️ CONSOLE VIEW"]
    B --> C["🎯 CONTROLLER"]
    C --> D["📦 REPOSITORY"]
    D --> E[("🗂️ LinkedHashMap")]
    
    F["MODEL"] -.-> C
    G["CUSTOM EXCEPTIONS"] -.-> C
    
    style A fill:#102A43,stroke:#00BFA6,color:#FFFFFF
    style B fill:#102A43,stroke:#00BFA6,color:#FFFFFF
    style C fill:#102A43,stroke:#536DFE,color:#FFFFFF
    style D fill:#102A43,stroke:#536DFE,color:#FFFFFF
    style E fill:#102A43,stroke:#00BFA6,color:#FFFFFF
    style F fill:#102A43,stroke:#ED8B00,color:#FFFFFF
    style G fill:#102A43,stroke:#ED8B00,color:#FFFFFF
```

| Layer | Responsibility |
|:---|:---|
| Model | Defines Person, Patient and Doctor entities |
| View | Displays menus and accepts user input |
| Controller | Handles application operations |
| Repository | Performs CRUD and data management |
| Interfaces | Defines generic repository contracts |
| Exceptions | Handles duplicate and missing records |

## ◈ 05 — Project Structure

```text
Hospital-Management-System/
│
├── src/
│   └── hospital/
│       │
│       ├── Main.java
│       │
│       ├── controller/
│       │   └── HospitalController.java
│       │
│       ├── exceptions/
│       │   ├── DuplicateRecordException.java
│       │   └── RecordNotFoundException.java
│       │
│       ├── interfaces/
│       │   └── IRepository.java
│       │
│       ├── model/
│       │   ├── Person.java
│       │   ├── Patient.java
│       │   └── Doctor.java
│       │
│       ├── repository/
│       │   ├── InMemoryRepository.java
│       │   ├── PatientRepository.java
│       │   └── DoctorRepository.java
│       │
│       └── view/
│           └── ConsoleView.java
│
├── .gitignore
└── README.md
```

## ◈ 06 — Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Java Development Kit (JDK 17 or later)
- Visual Studio Code or another Java IDE
- Git

### ① Clone the repository

```bash
git clone https://github.com/GOKU-999/Hospital-Management-System.git
```

### ② Open the project directory

```bash
cd Hospital-Management-System
```

### ③ Compile the application

```bash
javac -d out -sourcepath src src/hospital/Main.java
```

### ④ Execute the application

```bash
java -cp out hospital.Main
```

## ◈ 07 — Application Preview

When the program starts, the console displays a menu similar to this:

```text
╔══════════════════════════════════════════╗
║                                          ║
║       🏥 HOSPITAL MANAGEMENT SYSTEM      ║
║                                          ║
╠══════════════════════════════════════════╣
║                                          ║
║       1. Patient Management              ║
║       2. Doctor Management               ║
║       3. Exit                            ║
║                                          ║
╚══════════════════════════════════════════╝

Enter your choice:
```

## ◈ 08 — OOP Concepts Demonstrated

| Concept | Implementation |
|:---|:---|
| Encapsulation | Private fields and public methods |
| Inheritance | Patient and Doctor extend Person |
| Abstraction | Abstract Person class |
| Polymorphism | Common person-related behavior |
| Generics | Generic IRepository interface |
| Exception Handling | Custom runtime exceptions |
| CRUD | Create, Read, Update and Delete |

## ◈ 09 — Current Limitations

This is an educational, in-memory implementation.

- No permanent database storage.
- Records are lost when the application exits.
- No graphical user interface.
- No authentication system.
- No online appointment functionality.

### 🔭 Future Development Roadmap

Potential improvements include:

- [ ] MySQL database integration using JDBC
- [ ] Permanent record storage
- [ ] Java Swing / JavaFX interface
- [ ] Admin and staff authentication
- [ ] Appointment scheduling
- [ ] Medical history management
- [ ] Billing and payment management

## ◈ 10 — Learning Objectives

This project provides practical experience with:

- Core Java programming.
- Object-Oriented Programming.
- MVC architecture.
- Repository design pattern.
- Generic programming.
- CRUD implementation.
- Exception handling.
- Git and GitHub workflows.

---

<div align="center">

## ✦ BUILT WITH JAVA. DESIGNED FOR LEARNING. ✦

**Developed by GOKU-999**

[![GitHub](https://img.shields.io/badge/GitHub-GOKU--999-181717?style=for-the-badge&logo=github)](https://github.com/GOKU-999)

<br/>

*An academic project exploring modular software design and Core Java.*

**⭐ If you find this project useful, consider starring the repository!**

</div>
