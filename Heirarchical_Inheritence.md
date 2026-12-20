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
class Person:
    def get_name(self):
        self.name = input("Enter Name: ")

    def display_name(self):
        print("Name:", self.name)

class Employee(Person):
    def get_employee(self):
        self.get_name()
        self.emp_id = int(input("Enter Employee ID: "))
        self.salary = float(input("Enter Salary: "))

    def display_employee(self):
        self.display_name()
        print("Employee ID:", self.emp_id)
        print("Salary:", self.salary)

class Patient(Person):
    def get_patient(self):
        self.get_name()
        self.age = int(input("Enter Age: "))
        self.disease = input("Enter Disease: ")

    def display_patient(self):
        self.display_name()
        print("Age:", self.age)
        print("Disease:", self.disease)

e = Employee()
p = Patient()

print("Enter Employee Details:")
e.get_employee()

print("Enter Patient Details:")
p.get_patient()

print("\nEmployee Details:")
e.display_employee()

print("\nPatient Details:")
p.display_patient()
```

## Sample Output
```
Enter Employee Details:
Enter Name: Arun
Enter Employee ID: 101
Enter Salary: 25000

Enter Patient Details:
Enter Name: Ravi
Enter Age: 30
Enter Disease: Fever

Employee Details:
Name: Arun
Employee ID: 101
Salary: 25000.0

Patient Details:
Name: Ravi
Age: 30
Disease: Fever
```

## Result
The Python program was successfully written to demonstrate Hierarchical Inheritance by accepting and displaying Employee and Patient details using a common parent class.


