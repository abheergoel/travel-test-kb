# Plan: TA-12 Student group booking form

Add a form where a group leader (for example a teacher) can ask to book a trip for a student group. The app repository is
empty today, so this plan is a draft built on stated assumptions. It has to be confirmed before anyone builds it. If the
ticket really is only a demo placeholder, the reporter should say so and the plan can be dropped.

**Assumptions (unconfirmed):**
- A1. The form is a single page in a web front end. It sends a booking *request*. It does not take payment or confirm seats.
- A2. Fields: group/school name, contact name, contact email, contact phone, destination or trip, preferred start and end
  dates, number of students, number of accompanying adults, notes.
- A3. Rules: every field except phone and notes is required. Email must be valid. End date is not before start date. Start
  date is in the future. At least 1 student and at least 1 adult.
- A4. On success the user sees a confirmation message and the form clears. No email is sent yet.
- A5. The stack is not chosen. React for the front end is assumed only as a placeholder (see open points).

## Changes

### travel-test-app
- Scaffold the app (stack to be confirmed by the architect). Add a test runner and a lint setup.
- Add a `StudentGroupBookingForm` component with the fields in A2 and the checks in A3. Show an error next to each field
  that fails.
- Add a page/route for the form, for example `/group-booking`.
- Add a submit handler. Where it sends the request depends on open point 2. Until a backend exists, keep it behind one
  function so it can be swapped later.
- Add a confirmation state (A4) and an error state if sending fails.

### travel-test-kb
- Add a short product note on student group bookings once the questions are answered: who uses it, the fields and the rules.

## Data

- A booking request with the fields in A2, plus a created time and a status (`new`). Where it is stored depends on open
  point 2. No tables exist today.

## Steps

1. Agree the stack and scaffold the app with one passing test. (Reviewable alone.)
2. Build the form with fields and labels, with no checks yet.
3. Add the field checks and error messages.
4. Add submit, the confirmation state and the failure state, against a stubbed sender.
5. Connect the real sender once open point 2 is settled.
6. Write the product note in the knowledge base.

## Tests

- Component tests: each required field shows an error when empty. A bad email is rejected. An end date before the start
  date is rejected. A past start date is rejected. Zero students or zero adults is rejected.
- Component test: a valid form calls the sender once with the entered values and shows the confirmation.
- Component test: when the sender fails, an error shows and the entered values stay.
- Accessibility check: every field has a label, and errors are announced to screen readers.
- No existing tests to keep passing: the repository has none.

## Risks and open points

1. Is this meant to be built? The description calls it a dummy for a UI demo. Reporter to confirm.
2. Where does a request go: a new backend, an email to staff, or nowhere (front end only for the demo)? This decides steps
   4–5 and the Data section.
3. Fields and rules (A2, A3) and group size limits are guesses. A BA should confirm.
4. Stack choice is open. Settled by the architect.
5. Student data may include minors' details. If the form collects anything about students beyond a count, privacy rules
   apply. The plan avoids this by asking only for counts.
