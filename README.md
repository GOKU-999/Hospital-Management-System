# 🏥 Hospital Management System

A console-based **Hospital Management System** developed using **Core Java** and the **MVC (Model-View-Controller) architecture**. This project demonstrates Object-Oriented Programming (OOP), exception handling, generic programming, and the Repository design pattern.

The application allows users to manage patient and doctor records through a simple menu-driven interface.

---

## 📌 Project Overview

| Project Details | Description |
|---|---|
| Project Name | Hospital Management System |
| Programming Language | Java |
| Java Version | Java 17 or later |
| Architecture | MVC (Model-View-Controller) |
| Design Pattern | Repository Pattern |
| Data Storage | In-Memory (LinkedHashMap) |
| Interface | Console-Based Application |
| IDE | Visual Studio Code |
| Project Type | Academic / Educational Project |

---

## ✨ Features

### 👨‍⚕️ Patient Management
- Add new patient records.
- View all registered patients.
- Search patients using their unique ID.
- Update existing patient information.
- Delete patient records.
- Validate patient details before saving.

### 🩺 Doctor Management
- Add new doctor records.
- View all registered doctors.
- Search doctors using their unique ID.
- Update existing doctor information.
- Delete doctor records.
- Manage doctor specialization and contact information.

### ⚙️ Technical Features
- Object-Oriented Programming (OOP).
- MVC architectural implementation.
- Repository design pattern.
- Generic interfaces and classes.
- Inheritance and abstraction.
- Encapsulation.
- Custom exception handling.
- Input validation.
- In-memory data management using `LinkedHashMap`.

---

## 🏗️ Project Architecture

This project follows the **MVC (Model-View-Controller)** architecture.

| Component | Responsibility |
|---|---|
| Model | Represents patient and doctor data. |
| View | Handles console input and displays output. |
| Controller | Processes user requests and coordinates operations. |
| Repository | Manages data storage and CRUD operations. |
| Interfaces | Defines common repository operations. |
| Exceptions | Handles application-specific errors. |

### Application Workflow

```text
          USER
            |
            v
       CONSOLE VIEW
            |
            v
        CONTROLLER
            |
            v
         REPOSITORY
            |
            v
       IN-MEMORY DATA
        (LinkedHashMap)
```

---

## 📂 Project Structure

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

## 🛠️ Requirements

Before running this project, make sure you have installed:

- Java Development Kit (JDK 17 or later).
- Visual Studio Code.
- Git (optional, for version control).
- VS Code Java Extension Pack (recommended).

---

## 🚀 Installation and Execution

### Step 1: Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/GOKU-999/Hospital-Management-System.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Hospital-Management-System
```

### Step 3: Compile the Java Application

```bash
javac -d out -sourcepath src src/hospital/Main.java
```

### Step 4: Run the Application

```bash
java -cp out hospital.Main
```

---

## 💻 Application Menu

After successful execution, the application displays a menu similar to:

```text
====================================
       HOSPITAL MANAGEMENT SYSTEM
====================================

1. Patient Management
2. Doctor Management
3. Exit

Enter your choice:
```

Users can select the required operation and manage patient or doctor records through the console.

---

## 🧩 Object-Oriented Programming Concepts Used

| Concept | Implementation |
|---|---|
| Encapsulation | Private data members and public methods |
| Inheritance | Patient and Doctor extend Person |
| Abstraction | Abstract Person class |
| Polymorphism | Common person-related operations |
| Generics | Generic IRepository and repository classes |
| Exception Handling | Custom runtime exceptions |

---

## 🔐 Validation and Exception Handling

The application includes basic validation to maintain data consistency.

- Patient age must be between 0 and 120.
- Phone numbers must contain 10 digits.
- Required text fields cannot be blank.
- Blood group must be valid.
- Duplicate record IDs are not allowed.
- Searching, updating, or deleting a non-existing record raises an appropriate exception.

---

## ⚠️ Current Limitations

- Data is stored in memory using `LinkedHashMap`.
- Records are not permanently stored.
- All data is lost when the application terminates.
- The application uses a console-based interface.
- No database connection is implemented.

---

## 🔮 Future Enhancements

The project can be extended with the following features:

- MySQL database integration using JDBC.
- Permanent patient and doctor record storage.
- Graphical User Interface (GUI) using Java Swing or JavaFX.
- User authentication and role-based access.
- Appointment scheduling.
- Medical history management.
- Billing and payment management.
- Hospital staff management.

---

## 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Core Java programming.
- Object-Oriented Programming principles.
- MVC software architecture.
- Repository design pattern.
- Generic programming.
- Java exception handling.
- CRUD operations.
- Git and GitHub version control.

---

## 👨‍💻 Author

**GOKU-999**

GitHub Profile: [https://github.com/GOKU-999](https://github.com/GOKU-999)

---

## 📄 License

This project is developed for educational and academic purposes. You may study and modify the source code for learning purposes.

---

⭐ If you find this project useful, consider giving the repository a star on GitHub!
