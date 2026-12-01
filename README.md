# 🏥 MediCore | Hospital Management System

<p align="center">
  <img src="https://img.shields.io/badge/JAVA-17%2B-orange?style=for-the-badge&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/ARCHITECTURE-MVC-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DESIGN-REPOSITORY-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-16A34A?style=for-the-badge" />
</p>

<p align="center">
  <b>A simple, structured and modular hospital management application built with Core Java.</b>
  <br />
  Designed to demonstrate clean architecture, object-oriented programming and efficient record management.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-features">Features</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-author">Author</a>
</p>

---

## ◈ 01 — Overview

**MediCore** is a console-based Hospital Management System developed using Core Java and the Model-View-Controller (MVC) architectural pattern.

The application provides a structured way to manage hospital patient and doctor records through menu-driven operations.

Rather than placing all application logic in a single class, the project follows a modular design that separates data models, business logic, user interaction and data storage.

> **Project Philosophy:** Clean structure. Reusable components. Organized code.

---

## ◈ 02 — Features

<table>
<tr>
<td width="50%">

### 👤 Patient Management

- Add patient records
- View all patients
- Search by patient ID
- Update patient information
- Delete patient records
- Validate patient details

</td>
<td width="50%">

### 🩺 Doctor Management

- Register doctors
- View all doctors
- Search by doctor ID
- Update doctor information
- Delete doctor records
- Manage specialization details

</td>
</tr>
<tr>
<td width="50%">

### ⚙️ Core Functionality

- CRUD operations
- In-memory data management
- Input validation
- Duplicate ID detection
- Record-not-found handling

</td>
<td width="50%">

### 🧩 Java Concepts

- Object-Oriented Programming
- Inheritance and abstraction
- Encapsulation
- Generics
- Custom exceptions
- Repository pattern

</td>
</tr>
</table>

---

## ◈ 03 — Technology Stack

| Technology | Purpose |
|:---|:---|
| ☕ Core Java | Application development |
| Java 17+ | Development environment |
| MVC | Application architecture |
| Repository Pattern | Data access abstraction |
| LinkedHashMap | In-memory record storage |
| VS Code | Development environment |
| Git & GitHub | Version control |

---

## ◈ 04 — System Architecture

The application follows the **Model-View-Controller (MVC)** architecture with a Repository layer for data management.

```mermaid
flowchart TD
    A["👤 User"] --> B["🖥️ Console View"]
    B --> C["⚙️ Hospital Controller"]
    C --> D["📦 Repository Layer"]
    D --> E[("🗃️ LinkedHashMap")]
    C --> F["📋 Model Layer"]
    F --> G["Patient"]
    F --> H["Doctor"]
    C --> I["⚠️ Custom Exceptions"]
```

### Architecture Breakdown

| Layer | Responsibility |
|:---|:---|
| Model | Defines Patient, Doctor and Person entities |
| View | Displays menus and accepts user input |
| Controller | Coordinates application operations |
| Repository | Performs record management operations |
| Interfaces | Defines generic repository contracts |
| Exceptions | Handles application-specific errors |

---

## ◈ 05 — Project Structure

```text
HospitalManagementSystem/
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

---

## ◈ 06 — Application Workflow

```mermaid
flowchart TD
    A([Start Application]) --> B["Display Main Menu"]
    B --> C{"Select Operation"}
    C -->|Patient| D["Patient Management"]
    C -->|Doctor| E["Doctor Management"]
    C -->|Exit| F([Exit Application])
    D --> G["Perform CRUD Operation"]
    E --> G
    G --> H["Validate Input"]
    H --> I["Update Repository"]
    I --> B
```

---

## ◈ 07 — Installation & Execution

### Prerequisites

- Java Development Kit (JDK 17 or later)
- Visual Studio Code
- Git
- Java Extension Pack for VS Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/GOKU-999/Hospital-Management-System.git
```

### 2. Open Project Directory

```bash
cd Hospital-Management-System
```

### 3. Compile the Application

```bash
javac -d out -sourcepath src src/hospital/Main.java
```

### 4. Run the Application

```bash
java -cp out hospital.Main
```

---

## ◈ 08 — Menu Preview

The application provides a simple console-based interface.

```text
╔══════════════════════════════════════╗
║                                      ║
║       HOSPITAL MANAGEMENT SYSTEM     ║
║                                      ║
╠══════════════════════════════════════╣
║                                      ║
║       1. Patient Management          ║
║       2. Doctor Management           ║
║       3. Exit                        ║
║                                      ║
╚══════════════════════════════════════╝

Enter your choice:
```

---

## ◈ 09 — Validation & Exception Handling

The application implements basic data validation and custom exceptions.

| Validation | Rule |
|:---|:---|
| Patient Age | Between 0 and 120 |
| Phone Number | Exactly 10 digits |
| Required Fields | Cannot be blank |
| Blood Group | Must be valid |
| Record ID | Must be unique |
| Record Search | Missing records raise an exception |

**Custom Exceptions:**

- `DuplicateRecordException`
- `RecordNotFoundException`

---

## ◈ 10 — OOP Concepts Implemented

| Concept | Application |
|:---|:---|
| Encapsulation | Private fields and public methods |
| Inheritance | Patient and Doctor extend Person |
| Abstraction | Abstract Person superclass |
| Polymorphism | Shared entity and repository abstractions |
| Generics | Reusable IRepository and repository implementation |
| Exception Handling | Custom runtime exceptions |

---

## ◈ 11 — Current Limitations

- Data is stored in memory using `LinkedHashMap`.
- No permanent database storage.
- All records are lost when the application closes.
- The interface is console-based.
- No authentication system is implemented.

## ◈ 12 — Future Enhancements

- [ ] MySQL database integration using JDBC
- [ ] Java Swing / JavaFX graphical interface
- [ ] User login and authentication
- [ ] Appointment scheduling
- [ ] Medical history management
- [ ] Billing and payment management
- [ ] Permanent patient and doctor records

---

## ◈ 13 — Learning Outcomes

This project demonstrates practical knowledge of:

- Core Java programming
- Object-Oriented Programming
- MVC architecture
- Repository design pattern
- Generic programming
- Exception handling
- CRUD operations
- Modular software development
- Git and GitHub

---

## ◈ 14 — Author

<p align="center">
  <b>GOKU-999</b>
  <br />
  Java Developer | Computer Science & Engineering Student
  <br /><br />
  <a href="https://github.com/GOKU-999">
    <img src="https://img.shields.io/badge/GitHub-Visit%20Profile-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://github.com/GOKU-999/Hospital-Management-System">
    <img src="https://img.shields.io/badge/Repository-Explore%20Project-2563EB?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <b>Built with ☕ Java and a focus on clean code.</b>
  <br />
  <sub>Educational Project • Core Java • MVC Architecture</sub>
</p>
