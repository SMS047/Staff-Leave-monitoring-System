# Web-Based Staff Leave Monitoring System

A full-stack web application designed to streamline the process of applying for, tracking, and managing staff leaves within an academic department. This system replaces manual paperwork with a centralized digital dashboard, offering distinct role-based access for Staff and the Head of Department (HOD).

## 🚀 Features

### For Staff (Teaching & Non-Teaching)
* **Secure Authentication:** Unique user login and registration.
* **Interactive Dashboard:** Real-time visibility of total yearly quota, leaves taken, and remaining balances.
* **Automated Entitlement Tracking:** Tracks distinct leave categories:
  * Paid Leave (10 days/year)
  * Unpaid Leave (20 days/year)
  * Medical Leave (Enforces a minimum 7-day application rule)
* **Application Portal:** Apply for leave by selecting date ranges and providing a reason.

### For Head of Department (HOD)
* **Admin Dashboard:** Displays today's date and a real-time count of staff present vs. absent based on approved leaves.
* **Approval Workflow:** Review pending requests with options to **Approve** or **Reject** (with comments).
* **Automated Deductions:** Approved leaves automatically deduct from the respective applicant's yearly balance.

## 💻 Technology Stack

This project is built using a standard LAMP/WAMP stack architecture:
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
* **Backend:** PHP (Core)
* **Database:** MySQL

## Project Pipeline (Structure)
├── index.php             # Landing page / Redirect to login
├── login.php             # User authentication
├── register.php          # New staff registration
├── dashboard.php         # Staff interface & balance viewer
├── hod_dashboard.php     # HOD overview & attendance tracking
├── apply_leave.php       # Leave submission form logic
├── approve_leave.php     # HOD approval/rejection logic
├── logout.php            # Session termination
├── /css                  # Stylesheets
└── /database             # Contains leave_system.sql for DB setup


### Prerequisites
* Used XAMP web server environment.
* Git for cloning and display.

### Step-by-Step Guide

1. **Clone the Repository**
   ```bash
   git clone [https://github.com/SMS047/Staff-Leave-monitoring-System.git](https://github.com/SMS047/Staff-Leave-monitoring-System.git)
