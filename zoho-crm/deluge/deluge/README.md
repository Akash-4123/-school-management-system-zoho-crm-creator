# ⚙️ Deluge Custom Functions – School Management System

## 📌 Overview

This folder contains custom Deluge functions developed for the School Management System.

These functions connect **Zoho CRM with Zoho Creator** to retrieve student information for the Parent Access Portal and Student 360 Dashboard.

## 🚀 Integration Function

### `getStudent360()`

A custom Deluge function that retrieves student-related information from Zoho CRM using the parent's email address.

### 📋 Information Retrieved

| Feature | Description |
|---|---|
| Student Profile | Student ID, name, class, section and academic year |
| Attendance | Attendance records and attendance percentage |
| Examination | Subject-wise marks, grades and overall percentage |
| Fees | Total fees, amount paid and outstanding amount |
| Payment History | Payment date, amount and payment mode |

## 🔗 Technologies Used

- Zoho Deluge
- Zoho CRM APIs
- Zoho CRM Modules
- Zoho Creator Integration

## 🔄 Integration Workflow

1. Parent accesses the Parent Access Portal.
2. The portal uses the parent's email to request student information.
3. The Deluge function searches the relevant records in Zoho CRM.
4. Student profile, attendance, examination, fees and payment information are retrieved.
5. The retrieved information is returned to Zoho Creator for display.

## 🎯 Purpose

To enable integrated student information retrieval and provide parents with a centralized view of their child's academic and financial information.
