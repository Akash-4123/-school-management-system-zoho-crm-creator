# 🏫 School Management System
### Zoho CRM + Zoho Creator Integration

<p align="center">
  <strong>A centralized school administration solution with a dedicated Parent Access Portal.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Zoho%20CRM-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Zoho%20Creator-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-Deluge-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Integration-Zoho%20CRM%20API-purple?style=for-the-badge" />
</p>

---

## 📌 About the Project

The **School Management System** is developed using **Zoho CRM and Zoho Creator** to simplify school administration and improve access to student information.

Zoho CRM manages the school's core administrative activities, while Zoho Creator provides a Parent Access Portal where parents can view relevant student information through an integrated Student 360 Dashboard.

The two platforms communicate through **Deluge custom functions and Zoho CRM APIs**.

## ✨ Key Features

### 🔹 Zoho CRM – School Administration

| Module | Purpose |
|---|---|
| Admission Enquiry | Manage student admission enquiries |
| Student Management | Maintain student records and profiles |
| Class & Section | Organize students by class and section |
| Academic Year | Manage academic year information |
| Attendance | Record and monitor student attendance |
| Examinations & Marks | Maintain examination and marks records |
| Fees & Payments | Track fee details and payment history |
| Reports | View and analyze school records |
| Workflow Automation | Automate administrative processes |

### 🔹 Zoho Creator – Parent Access Portal

- 🔐 Parent login and access portal
- 👨‍🎓 Student 360 Dashboard
- 📋 Student profile information
- 📅 Attendance details and summary
- 📝 Examination results and marks
- 💰 Fee details and outstanding amounts
- 🧾 Payment history

### 🔹 CRM–Creator Integration

- Integration between Zoho CRM and Zoho Creator.
- Deluge custom function development.
- Zoho CRM API integration.
- Retrieval of student information using parent email.
- Fetching attendance, examination, fees, and payment details.
- Dynamic data display in the Parent Access Portal.

## 🛠️ Technologies Used

| Technology | Application |
|---|---|
| Zoho CRM | School administration and data management |
| Zoho Creator | Parent Access Portal |
| Deluge | Custom functions and automation |
| Zoho CRM APIs | CRM–Creator integration |
| Workflows | Process automation |

## 🏗️ Project Architecture

```text
              SCHOOL MANAGEMENT SYSTEM
                         |
             -------------------------
             |                       |
          ZOHO CRM              ZOHO CREATOR
             |                       |
      Student Management       Parent Access Portal
      Attendance               Student 360 Dashboard
      Examinations              Parent Login
      Fees & Payments                 |
             |                       |
             -----------   -----------
                        |
                 DELUGE FUNCTIONS
                        |
                  ZOHO CRM APIs
                        |
               STUDENT INFORMATION
               ATTENDANCE DETAILS
               EXAMINATION RESULTS
               FEES & PAYMENTS
```

## 📸 Project Screenshots

Explore the `zoho-crm/screenshots/` folder to view screenshots of the CRM implementation, including student management, admissions, attendance, examinations, fees, and reports.

## 📂 Repository Structure

```text
school-management-system-zoho-crm-creator/
│
├── README.md
│
├── zoho-crm/
│   ├── README.md
│   ├── screenshots/
│   └── deluge/
│       └── getStudent360.deluge
│
└── zoho-creator/
    └── School_Parent_Portal.ds
```

## ⚙️ Important Integration Function

**`getStudent360()`**

A custom Deluge function that retrieves student-related information from Zoho CRM, including:

- Student profile
- Attendance records and percentage
- Examination marks and overall percentage
- Fee details and outstanding amount
- Payment history

This function supports the Student 360 experience in the Parent Access Portal.

## 🎯 Project Objective

To develop an integrated school management solution that simplifies administrative operations, organizes student information, and gives parents convenient access to their children's academic and financial details.

---

<p align="center">
  <strong>Built using Zoho CRM | Zoho Creator | Deluge</strong>
  <br>
  <em>School Management System – Academic Administration Made Simpler.</em>
</p>
