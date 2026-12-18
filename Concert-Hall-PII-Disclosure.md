# Exploit Title: Code-Projects Concert Hall V1.0 - Unauthenticated Customer PII Disclosure

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The AJAX endpoint ajax_php/myConcert_Get_BookedSeats.php returns full
booking records — including customer name, email address, and ticket
UUID — to any unauthenticated request. The application has no login or
session system, so this data is exposed to any visitor who knows (or
enumerates) a valid event/date/venue combination.

# Steps to Reproduce:
1. Send a POST request to:
   http://localhost/concert-hall/ajax_php/myConcert_Get_BookedSeats.php
   with a valid serverEvent, serverDate, and serverVenue (obtainable from
   the public events list).
2. Observe the JSON response contains full customer booking records
   (name, email, ticket UUID) for every booking under that event, with no
   authentication required.

# Impact:
Mass disclosure of customer personal data (names, email addresses) for
anyone who has ever booked a ticket, exploitable by any unauthenticated
visitor.

# CWE: CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor)
