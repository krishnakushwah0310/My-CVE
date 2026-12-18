# Exploit Title: Code-Projects Concert Hall V1.0 - SQL Injection (serverEvent/serverDate/serverVenue)

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The AJAX endpoint ajax_php/myConcert_Get_BookedSeats.php accepts the
parameters serverEvent, serverDate, and serverVenue and passes them directly
into a SQL query without parameterization. This allows an unauthenticated
attacker to perform UNION-based and time-based SQL injection, and also
causes the endpoint to directly return booking records (including customer
PII — see related finding) without any authentication.

# Steps to Reproduce:
1. Send a POST request to:
   http://localhost/concert-hall/ajax_php/myConcert_Get_BookedSeats.php
2. In any of serverEvent, serverDate, or serverVenue, submit a payload such
   as:
   ' OR '1'='1
   or a time-based payload:
   ' AND (SELECT 1 FROM (SELECT SLEEP(5))a)-- -
3. Observe altered query behavior / response delay confirming SQL
   injection.

# Impact:
Full unauthenticated read access to the backend database. The same endpoint
also leaks all booking records (customer name, email, ticket UUID) with no
injection required, compounding the impact.

# CWE: CWE-89 (SQL Injection)
