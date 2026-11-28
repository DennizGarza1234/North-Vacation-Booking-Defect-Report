\# North Vacation Booking — Defect Report



\*\*Test Date:\*\* November 27, 2026  

\*\*Reporter:\*\* Student Tester  

\*\*Application:\*\* North Vacation Booking  

\*\*Environment:\*\* Windows desktop, Google Chrome, local development application  

\*\*Status:\*\* Open



\## Defect 1: Maximum Guest Limit Is Not Enforced



\- \*\*Defect ID:\*\* DEF-001

\- \*\*Title:\*\* Application accepts bookings with more than 12 guests

\- \*\*Preconditions:\*\* The application is running and a rental is available.

\- \*\*Steps to Reproduce:\*\*

&#x20; 1. Open the Add Booking page.

&#x20; 2. Select a rental.

&#x20; 3. Enter a date.

&#x20; 4. Enter 13 guests.

&#x20; 5. Submit the booking.

\- \*\*Expected Result:\*\* The application rejects the booking and displays a validation error because the maximum is 12 guests.

\- \*\*Actual Result:\*\* The application accepts the booking with 13 guests.

\- \*\*Severity:\*\* Medium

\- \*\*Priority:\*\* High

\- \*\*Status:\*\* Open

\- \*\*Related Requirement:\*\* Guests must be between 1 and 12.

\- \*\*Evidence:\*\* Screenshot showing a booking with 13 guests.

\- \*\*Additional Testing:\*\* Zero guests were rejected, and 12 guests were accepted.



\## Defect 2: Checkout Date and Booking Length Are Missing



\- \*\*Defect ID:\*\* DEF-002

\- \*\*Title:\*\* Booking form only provides one date field

\- \*\*Preconditions:\*\* The application is running.

\- \*\*Steps to Reproduce:\*\*

&#x20; 1. Open the Add Booking page.

&#x20; 2. Examine the booking form.

&#x20; 3. Look for check-in and checkout date fields.

\- \*\*Expected Result:\*\* The form provides check-in and checkout dates so users can select a stay between 1 and 31 nights.

\- \*\*Actual Result:\*\* The form only provides one date field.

\- \*\*Severity:\*\* High

\- \*\*Priority:\*\* High

\- \*\*Status:\*\* Open

\- \*\*Related Requirement:\*\* Reservations must be between 1 and 31 nights, with check-in before checkout.

\- \*\*Evidence:\*\* Observation of the Add Booking form.



\## Defect 3: Cleaning Fee Is Not Displayed



\- \*\*Defect ID:\*\* DEF-003

\- \*\*Title:\*\* Booking page does not display a price breakdown or cleaning fee

\- \*\*Preconditions:\*\* The application is running and a rental is available.

\- \*\*Steps to Reproduce:\*\*

&#x20; 1. Open the Add Booking page.

&#x20; 2. Select a rental.

&#x20; 3. Examine the booking information and pricing displayed.

\- \*\*Expected Result:\*\* The booking displays a price breakdown that includes the one-time $50 cleaning fee.

\- \*\*Actual Result:\*\* No price breakdown or cleaning fee is displayed.

\- \*\*Severity:\*\* Medium

\- \*\*Priority:\*\* Medium

\- \*\*Status:\*\* Open

\- \*\*Related Requirement:\*\* A one-time $50 cleaning fee must be included.

\- \*\*Evidence:\*\* Observation of the booking page.

\- \*\*Additional Testing:\*\* Whether the fee is included in the stored booking total has not been verified.



\## Defect 4: Duplicate Bookings Are Allowed



\- \*\*Defect ID:\*\* DEF-004

\- \*\*Title:\*\* Application allows the same rental to be booked for the same date more than once

\- \*\*Preconditions:\*\* The application is running and a rental can be selected.

\- \*\*Steps to Reproduce:\*\*

&#x20; 1. Open the Add Booking page.

&#x20; 2. Select a rental and date.

&#x20; 3. Submit the booking.

&#x20; 4. Create another booking using the same rental and date.

\- \*\*Expected Result:\*\* The application checks availability and prevents a conflicting reservation.

\- \*\*Actual Result:\*\* The application accepts multiple bookings for the same rental and date.

\- \*\*Severity:\*\* High

\- \*\*Priority:\*\* High

\- \*\*Status:\*\* Open

\- \*\*Related Requirement:\*\* All requested nights must be available.

\- \*\*Evidence:\*\* Repeated booking test using the same rental and date.

\- \*\*Additional Testing:\*\* Overlapping multi-night reservations have not been tested.

