# Exploit Title: Code-Projects Concert Hall V1.0 - SQL Injection (serverHall_Id)

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The AJAX endpoint ajax_php/myConcert_Get_Hall_SeatsValue_toDraw.php takes the
parameter serverHall_Id and passes it directly into a SQL query without any
parameterization or sanitization. This allows an unauthenticated attacker to
perform UNION-based, time-based, and error-based SQL injection against the
backend MySQL database.

# Steps to Reproduce:
1. Send a POST request to:
   http://localhost/concert-hall/ajax_php/myConcert_Get_Hall_SeatsValue_toDraw.php
2. In the serverHall_Id parameter, submit a payload such as:
   1' AND (SELECT 1 FROM (SELECT SLEEP(5))a)-- -
   Observe a 5-second response delay, confirming time-based blind SQL
   injection.
3. Submit a UNION-based payload to extract data from other tables in the
   database.

# Impact:
Full unauthenticated read access to the backend database, including any
customer/booking tables, via a single unauthenticated endpoint.

# CWE: CWE-89 (SQL Injection)
