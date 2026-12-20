# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def __init__(self, name, age):
        self.name = name
        self.age = age

class Employee(Details):
    def __init__(self, name, age, salary):
        super().__init__(name, age)
        self.salary = salary

    def show(self):
        print("Employee Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Salary:", self.salary)

class Patient(Details):
    def __init__(self, name, age, disease):
        super().__init__(name, age)
        self.disease = disease

    def show(self):
        print("Patient Details")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Disease:", self.disease)

name = input("Enter employee name: ")
age = int(input("Enter employee age: "))
salary = int(input("Enter salary: "))
e = Employee(name, age, salary)

name = input("Enter patient name: ")
age = int(input("Enter patient age: "))
disease = input("Enter disease: ")
p = Patient(name, age, disease)

e.show()
p.show()
```
## Sample Output
```
Enter employee name: Ravi
Enter employee age: 25
Enter salary: 30000
Enter patient name: Priya
Enter patient age: 20
Enter disease: Fever

Employee Details
Name: Ravi
Age: 25
Salary: 30000

Patient Details
Name: Priya
Age: 20
Disease: Fever
```
## Result
Thus, the Python program successfully demonstrates hierarchical inheritance using the Details, Employee, and Patient classes.
