# Exploit Title: Code-Projects Hospital Management System V1.0 - Broken Access Control / Privilege Escalation

# Date: 01-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/hospital-management-system-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The session guard (session.php) only checks that $_SESSION['user'] exists in
the employee table — it never validates Employee_Type (role). As a result,
receptionist.php (employee create/update/delete panel, intended only for
role 3 / Receptionist) is reachable by any authenticated session, including
Doctor and Nurse accounts.

Because emp_type is accepted as free text with no server-side validation, a
low-privileged account (e.g. Nurse) can insert a new employee with
Employee_Type=1 (Doctor/Admin) and log in as that new account — a full
vertical privilege escalation.

# Steps to Reproduce:
1. Visit: http://localhost/HospitalManagementSystem-gh-pages/
2. Log in with a Nurse account (e.g. n1) — redirects to /nurse.php
3. Navigate directly to /receptionist.php
4. The full Employee Information panel (Insert/Update/Delete) renders
   despite the session belonging to a Nurse
5. Submit: emp_id=testadmin, emp_type=1, emp_first_name=Test, emp_last_name=Admin
6. Log out, log in as testadmin → redirected to /aboutme.php as a
   Doctor/Admin, with full access to all patient medical records

# Impact:
Any authenticated user (lowest privilege role) can escalate to full
administrator and gain access to all patient data, as well as delete any
employee account including the sole administrator (denial of service).

# CWE: CWE-862 (Missing Authorization)
