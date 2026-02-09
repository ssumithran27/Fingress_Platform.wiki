Overview of the Project:

The Hospital Appointment Management System manages the complete workflow of hospital operations by organizing patient, doctor, appointment information in a structured manner. It stores essential patient details such as name, gender, date of birth, blood group, mobile number, and address to maintain accurate records.
 
This document contains table definitions and sample records.
 
--- 
### Patient Table Structure
 
| Column Name           | Data Type      |
|-----------------------|----------------|
| PATIENT_ID            | AUTO INCREMENT |
| PATIENT_NAME          | VARCHAR(150)   |
| PATIENT_DOB           | DATE           |
| GENDER                | VARCHAR(150)   |
| PATIENT_CONTACT       | INT            |
| PATIENT_BLOOD_GROUP   | VARCHAR(150)   |
| DIAGNOSIS             | VARCHAR(150)   |
| CITY                  | VARCHAR(150)   |
 
### Sample Data
 
| PATIENT_ID | PATIENT_NAME | PATIENT_DOB | GENDER | PATIENT_CONTACT | PATIENT_BLOOD_GROUP | DIAGNOSIS   | CITY       |
|------------|--------------|-------------|--------|------------------|---------------------|-------------|------------|
| 1          | Ravi Kumar   | 1995-06-12  | Male   | 9876543210       | O+                  | Fever       | Chennai    |
| 2          | Anitha R     | 1998-02-25  | Female | 9123456789       | A+                  | Migraine    | Madurai    |
| 3          | Suresh M     | 1987-11-05  | Male   | 9988776655       | B+                  | Diabetes    | Coimbatore |
 
---
 
## Doctor Table
 
### Table Structure
 
| Column Name             | Data Type     |
|-------------------------|---------------|
| DOCTOR_ID               | AUTO INCREMENT|
| DOCTOR_NAME             | VARCHAR(150)  |
| DOCTOR_SPECIALIZATION   | VARCHAR(150)  |
| DOCTOR_AVAILABILITY     | VARCHAR(150)  |
 
### Sample Data
 
| DOCTOR_ID | DOCTOR_NAME   | DOCTOR_SPECIALIZATION | DOCTOR_AVAILABILITY |
|-----------|---------------|-----------------------|---------------------|
| 101       | Dr. Meena     | Cardiologist          | Mon–Fri 10AM–2PM    |
| 102       | Dr. Arjun     | Neurologist           | Tue–Sat 11AM–4PM    |
| 103       | Dr. Priya     | General Physician     | Mon–Sat 9AM–1PM     |
 
---
 
## Appointment Table
 
### Table Structure
 
| Column Name        | Data Type     |
|--------------------|---------------|
| APPOINTMENT_ID     | INT           |
| PATIENT_ID         | INT           |
| DOCTOR_ID          | INT           |
| APPOINTMENT_DATE   | DATE          |
| APPOINTMENT_TIME   | VARCHAR(150)  |
 
### Sample Data
 
| APPOINTMENT_ID | PATIENT_ID | DOCTOR_ID | APPOINTMENT_DATE | APPOINTMENT_TIME |
|----------------|------------|-----------|------------------|------------------|
| 5001           | 1          | 101       | 2026-02-10       | 10:30 AM         |
| 5002           | 2          | 102       | 2026-02-11       | 12:00 PM         |
| 5003           | 3          | 103       | 2026-02-12       | 09:45 AM         |
 
---

