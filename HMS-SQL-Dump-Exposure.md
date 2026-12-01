# Exploit Title: Code-Projects Hospital Management System V1.0 - Sensitive Information Disclosure (hms.sql)

# Date: 01-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/hospital-management-system-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71

# Description:
The project's SQL import/seed file (hms.sql) is deployed inside the public
web root and served without authentication as a static file.

# Steps to Reproduce:
1. Without any session/cookie, request:
   http://localhost/HospitalManagementSystem-gh-pages/hms.sql
2. Response: HTTP 200, ~14.3 KB, containing full CREATE TABLE statements
   and INSERT data for employee, patient, doctor, nurse, and receptionist
   tables

# Impact:
Full disclosure of all patient records and every valid employee ID, directly
enabling authentication bypass (see HMS-Auth-Bypass.md).

# CWE: CWE-538 (File and Directory Information Exposure)
