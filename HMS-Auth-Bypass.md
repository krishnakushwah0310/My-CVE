# Exploit Title: Code-Projects Hospital Management System V1.0 - Authentication Bypass (No Password Required)

# Date: 01-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/hospital-management-system-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
login.php authenticates a user solely by matching the submitted EMPID
against the employee table (SELECT * FROM employee WHERE
Employee_ID='$employeeid'). No password, token, or second factor is ever
verified — the password input field is commented out in index.php. Employee
IDs follow a short, predictable pattern (d1-d20, n1-n20, r1-r20).

# Steps to Reproduce:
1. Visit: http://localhost/HospitalManagementSystem-gh-pages/
2. Enter an Employee ID (e.g. d1) in the single "Employee ID" field and submit
3. The application immediately authenticates and redirects to the
   role-specific dashboard, exposing full patient medical records
   (diagnosis, complaint, blood type) — no password was ever requested

# Impact:
Total authentication bypass. Anyone who can reach the application, or guess
a short predictable ID, obtains a valid session for any seeded account.

# CWE: CWE-306 (Missing Authentication for Critical Function)
