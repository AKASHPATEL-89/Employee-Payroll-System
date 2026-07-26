# Employee-Payroll-System
# Employee Payroll Management System (C#)

A simple **C# Console Application** that demonstrates the core concepts of **Object-Oriented Programming (OOP)** by implementing an Employee Payroll Management System.

## 📌 Features

- Employee Payroll Calculation
- Full-Time Employee Salary Calculation
- Part-Time Employee Salary Calculation
- Interface Implementation (`IPayable`)
- Inheritance
- Method Overriding
- Runtime Polymorphism
- Console-Based Output

## 🛠 Technologies Used

- C#
- .NET Console Application
- Visual Studio / Visual Studio Code

## 📂 Project Structure

```
EmployeePayroll/
│── Program.cs
│── README.md
```

## 📖 OOP Concepts Used

### 1. Interface
- `IPayable`
- Defines the `CalculatePay()` method.

### 2. Inheritance
- `Employee` is the base class.
- `FullTimeEmployee` and `PartTimeEmployee` inherit from `Employee`.

### 3. Polymorphism
- `CalculatePay()` and `Display()` methods are overridden in derived classes.

### 4. Encapsulation
- Employee details are stored within classes.

## 👨‍💻 Classes

### Employee (Base Class)

Contains:
- Employee ID
- Employee Name
- Basic Salary

Methods:
- `CalculatePay()`
- `Display()`

---

### FullTimeEmployee

Additional Fields:
- Bonus
- HRA

Salary Formula:

```
Total Salary = Basic Salary + Bonus + HRA
```

---

### PartTimeEmployee

Additional Fields:
- Hours Worked
- Hourly Rate

Salary Formula:

```
Total Salary = Hours Worked × Hourly Rate
```

## ▶️ How to Run

### Using Visual Studio

1. Open the project.
2. Build the solution.
3. Press **Ctrl + F5** to run.

### Using .NET CLI

```bash
dotnet run
```

## 🖥 Sample Output

```
========== EMPLOYEE PAYROLL ==========

----- Full Time Employee -----
Employee ID : 101
Employee Name : Akash Singh
Basic Salary : 50000
Bonus : 8000
HRA : 5000
Total Salary : 63000

--------------------------------------

----- Part Time Employee -----
Employee ID : 102
Employee Name : Swati Patel
Hours Worked : 120
Hourly Rate : 300
Total Salary : 36000

--------------------------------------

----- Full Time Employee -----
Employee ID : 103
Employee Name : Anjali Singh
Basic Salary : 60000
Bonus : 10000
HRA : 7000
Total Salary : 77000

--------------------------------------

----- Part Time Employee -----
Employee ID : 104
Employee Name : Neha Singh
Hours Worked : 80
Hourly Rate : 400
Total Salary : 32000

--------------------------------------
```

## 🎯 Learning Objectives

This project helps understand:

- Object-Oriented Programming (OOP)
- Interfaces
- Inheritance
- Polymorphism
- Method Overriding
- Console Application Development in C#

## 🚀 Future Enhancements

- Employee Database Integration
- File Handling (Save Employee Records)
- Exception Handling
- Employee Search Feature
- Salary Report Generation
- GUI using Windows Forms or WPF

## 👨‍💻 Author

**Akash Singh**

B.Tech Computer Science & Engineering  
Marwadi University, Rajkot

---

⭐ If you found this project useful, consider giving it a star on GitHub!
