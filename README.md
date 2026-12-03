
# Student Management System

## Description

A console-based application designed to help school
administrators manage student records.

The application allows an authorized agent to register,
display, and search for students through an interactive
console menu.

## Features

### Authentication
- Login using a username and password.
- Maximum of three unsuccessful login attempts.
- Automatic application termination after failed attempts.

### Student Management
- Register new students.
- Validate unique student IDs.
- Automatically generate student usernames.
- Display all registered students in a tabular format.
- Search for students by their ID.
- Exit the application with confirmation.

### Input Validation
- Duplicate student ID prevention.
- Data type and value validation.
- Invalid menu selection handling.

## Technologies Used

- Java
- Java Development Kit (JDK)
- Git
- GitHub

## Programming Concepts

- Two-dimensional arrays
- Methods and functions
- Conditional statements
- Switch-case statements
- Loops
- String manipulation
- Input validation
- Console input and output

## Getting Started

### Prerequisites

- Java Development Kit (JDK)
- A terminal or Java-compatible IDE

### Installation

1. Clone the repository:

   git clone <repository-url>

2. Navigate to the source directory.

3. Compile the application:

   javac Main.java

4. Run the application:

   java Main

## Usage

### Login Credentials

| Field    | Value  |
|----------|--------|
| Username | examen |
| Password | 1234   |

These credentials are for demonstration purposes only.

### Main Menu

1. Register a new student
2. Display all students
3. Search for a student
4. Exit the application

### Username Generation

The student username is automatically generated using:

- First three letters of the last name
- First letter of the first name
- Year of birth

Example:

| Field      | Value    |
|------------|----------|
| Last Name  | Dupont   |
| First Name | Marie    |
| Birth Year | 2000     |
| Username   | dupm2000 |

## Screenshots
![Student Management System - Main Menu](https://github.com/mgracnazareno/GestiondesEtudiants/assets/47845955/daf86509-ba3f-4d43-8f29-35dec016e61d)
### Main Menu

![Main Menu](screenshots/main-menu.png)

## Project Purpose

This project was developed as an academic exercise to
practice fundamental programming concepts, problem-solving,
data management, and input validation.

## Author

Mary Grace Nazareno
