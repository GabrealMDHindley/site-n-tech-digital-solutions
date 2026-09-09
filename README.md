# N-Tech Digital Solutions LLC — website

Static single-page site (`index.html`, no build step) with two Vercel serverless
functions in `api/` for GoHighLevel calendar booking.

- Live domain / phone / email / address: see `CONFIG` in `index.html`.
- Booking calendar needs `GHL_API_KEY`, `GHL_LOCATION_ID`, `GHL_CALENDAR_ID` set as
  Vercel environment variables (the client's own GoHighLevel account) — without them
  the contact form and calendar degrade gracefully.
- Built and maintained via the Universal Business Studio
  (`clients/n-tech-digital-solutions/` in the studio repo).
