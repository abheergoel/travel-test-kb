# Decisions: TA-12

- **Collect student counts, not student names.** Keeps personal data about minors out of the first version. Set aside: a
  per-student list, which can come later if the business needs it.
- **Form sends a request, not a confirmed booking.** Nothing exists for availability or payment. Set aside: live booking.
- **Hide the sender behind one function.** The destination of a request is unknown, so the form can be built and tested
  first. Set aside: building a backend inside this ticket.
