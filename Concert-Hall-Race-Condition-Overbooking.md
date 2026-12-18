# Exploit Title: Code-Projects Concert Hall V1.0 - Race Condition Leading to Seat Overbooking

# Date: 17-12-2026
# Exploit Author: Krishna Kushwah
# Vendor Homepage: https://code-projects.org/
# Software Link: https://code-projects.org/concert-hall-in-php-css-javascript-and-mysql-free-download/
# Version: 1.0
# Tested on: Linux (Debian), Apache 2.4.71, PHP 8.2.28, MariaDB 10.11

# Description:
The seat booking endpoint ajax_php/myConcert_Buy_Ticket.php checks whether
a seat is available and then inserts the booking as two separate, 
non-atomic steps, with no database-level uniqueness constraint or
transaction locking. Sending concurrent requests for the same seat allows
multiple bookings (and duplicate ticket UUIDs) to be created for a single
seat.

# Steps to Reproduce:
1. Identify a specific available seat (serverTicketPlace) for a given
   event/venue/date.
2. Send multiple concurrent POST requests to
   ajax_php/myConcert_Buy_Ticket.php with the same serverTicketPlace,
   serverEvent, serverDate, and serverVenue values, but different
   serverName/serverEmail values.
3. Observe that more than one booking record is created for the same seat.

# Impact:
Double-booking of the same physical seat, and potential downstream ticket
validation issues from duplicate records.

# CWE: CWE-362 (Concurrent Execution using Shared Resource with Improper
Synchronization, "Race Condition")
