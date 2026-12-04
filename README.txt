PSJ SPORTS ARENA — ZEVRION PROJECT 002
INTERACTIVE CUSTOMER + FOUNDER DEMO
====================================

OPEN THE DEMO
1. Extract this ZIP file.
2. Open the PSJ_SPORTS_ARENA folder in VS Code.
3. Open index.html with Live Server (recommended), or open it directly in a browser.
4. Use the CUSTOMER WEBSITE for the customer booking journey.
5. Click FOUNDER in the header to open the founder demo portal.

CUSTOMER DEMO FLOW
1. Customer can use CUSTOMER LOGIN.
2. For Google-style demo login, choose CONTINUE WITH GOOGLE and enter a sample email/name. This is a simulation only; it does not connect to Google OAuth.
3. Or use the email demo form to create a local demo session.
4. Select Football or Cricket, choose a date and an available 30-minute slot.
5. Enter customer name, phone and email.
6. Select Cash at Venue or GPay / UPI Demo.
7. Submit the request. A demo booking ID is created and the slot becomes PENDING.
8. Open MY BOOKINGS to see the customer's request and status.

SLOT STATUS
- Available: no pending/confirmed demo booking exists for that date/time.
- Pending: a customer submitted a demo request; the slot is locked in this browser.
- Booked: the founder approved the request; the slot remains locked.
- Rejected or Cancelled: the slot becomes available again.

FOUNDER DEMO LOGIN
Founder ID: founder@psj.demo
Password: PSJ@2026

Founder dashboard features:
- View total, pending and confirmed demo bookings.
- View customer name, mobile, email, sport, date, time and payment choice.
- Approve or reject pending booking requests.
- Cancel confirmed demo bookings.
- Configure opening/closing hours.
- Configure phone, WhatsApp, Instagram, venue address and Maps link.
- Log out of the founder demo portal.

DEMO PAYMENT METHODS
- Cash at Venue: records “Payment due at venue”. The booking remains Pending until the founder approves it.
- GPay / UPI Demo: simulates a successful payment result for presentation. It does not open a UPI app, use a QR code, contact a payment gateway or transfer money. The booking remains Pending until founder approval.
- No actual payment is collected. Venue pricing has not been supplied, so the displayed amount remains unconfigured.

IMPORTANT DEMO LIMITATIONS
- This is a front-end demonstration, not a production booking service.
- Google sign-in is simulated. No Google OAuth or real Google account authentication is used.
- Founder login is a demo gate only. Credentials are visible in this README and the page; it is NOT secure authentication.
- Bookings, login session and venue settings are stored in browser localStorage/sessionStorage only.
- Demo records are not shared across devices, browsers or customers. Use the same browser profile for customer and founder demonstrations.
- Browser storage can be cleared by the user. Do not enter sensitive or real customer information.
- Demo slot locking works only within this browser. It cannot prevent two people on different devices from booking the same slot.
- No real UPI payment, refund, receipt, SMS, email, WhatsApp notification or server-side booking is performed.
- Do not accept real bookings or payments using this ZIP.

PRODUCTION WORK REQUIRED
Before launch, implement Firebase Authentication (Google and email/password), founder role authorization, Firestore booking records, trusted server/Cloud Function validation, atomic slot locking/transactions, payment gateway integration with verified callbacks, server-side status updates, privacy/security rules, backups and production testing.

BRANDING
PSJ = Yellow
SPORTS ARENA = Red
Website = Black + Neon Green + White
Powered by ZEVRION
