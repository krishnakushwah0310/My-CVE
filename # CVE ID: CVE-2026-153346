# Exploit Title: Code-Projects Hospital Management System V1.0 - Reflected Cross-Site Scripting (PHP_SELF)

# Date: 01-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/hospital-management-system-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28

# Description:
Both receptionist forms in receptionist.php set their action attribute
using the unescaped value of $_SERVER['PHP_SELF']:

<form action="<?php echo $_SERVER['PHP_SELF'];?>" method="POST">

PHP populates PHP_SELF with the full request path including any PATH_INFO
suffix, and the value is echoed with no htmlspecialchars()/encoding,
allowing an attacker to break out of the HTML attribute and inject script
via a crafted URL.

# Steps to Reproduce:
1. Log in as any user reaching receptionist.php
2. Visit:
   http://localhost/HospitalManagementSystem-gh-pages/receptionist.php/%22%3E%3Cscript%3Ealert(document.domain)%3C/script%3E
3. The injected <script> executes in the page, visible in the rendered
   form action attribute

# Impact:
Reflected script execution in the app origin when a logged-in user follows a
crafted link — enabling session theft and action forgery.

# CWE: CWE-79 (Reflected Cross-Site Scripting)
