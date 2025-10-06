
The Hospital Management System is a console-based application built using Java and JDBC for database connectivity with MySQL. It allows users to manage hospital operations efficiently, including managing patients, doctors and appointments. This project demonstrates fundamental Java programming, SQL database operations and JDBC connectivity.

Features:
Patient Management: Add, view, update patient records.

Doctor Management: Manage doctor information including specialization and availability.

Appointment Management: Schedule, update, and view appointments between patients and doctors.

Database Integration: Uses MySQL as backend for persistent data storage.

Technology Stack:
Programming Language: Java

Database: MySQL

Database Connectivity: JDBC (Java Database Connectivity)

IDE: Eclipse, IntelliJ IDEA, or NetBeans (any Java IDE)

Installation and Setup:
Prerequisites

Java Development Kit (JDK) installed.

MySQL Server installed and running.

IDE such as IntelliJ installed.

Steps

Clone or Download Project

git clone <repository-url>


Database Setup

Open MySQL and create a database:

CREATE DATABASE hospital;


Import the database schema (if provided as hospital.sql) or create required tables:

CREATE TABLE patients (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100),
  age INT,
  gender VARCHAR(10),
  location VARCHAR(15)
);

CREATE TABLE doctors (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100),
  specialization VARCHAR(50)
);

CREATE TABLE appointments (
  id INT PRIMARY KEY AUTO_INCREMENT,
  patient_id INT,
  doctor_id INT,
  appointment_date DATE,
  FOREIGN KEY(patient_id) REFERENCES patients(id),
  FOREIGN KEY(doctor_id) REFERENCES doctors(id)
);


Configure JDBC Connection

Update the database credentials in your Java code:

private static final String url = "jdbc:mysql://localhost:3306/hospital";
private static final String username = "root";
private static final String password = "your_mysql_password";


Run the Application

Compile and run HospitalManagementSystem.java in your IDE or via command line:

javac HospitalManagementSystem.java
java HospitalManagementSystem

Usage

Run the application.

Navigate the menu options:

Add/Update/Delete/View Patients

Add/Update/Delete/View Doctors

Schedule/View Appointments

Follow on-screen instructions for each operation.

Project Structure
HospitalManagementSystem/
│
├── src/
│   ├── HospitalManagementSystem.java
│   ├── Patient.java
│   ├── Doctor.java
│   └── Appointment.java
│
├── database/
│   └── hospital.sql
│
├── README.md
└── .gitignore

Future Enhancements

Add GUI using Java Swing or JavaFX.

Implement role-based access (Admin, Doctor, Receptionist).

Add billing and payment module.

Implement search and filter features for patients and doctors.
