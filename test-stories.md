# Fake stories for practising the QA skill

Each story has Acceptance Criteria (AC). Some are written to pass, one to fail, one ambiguous, on purpose.

## PRACTICE-1: Login success message (should pass)

- AC1: On `/login.html`, entering the test user's email and password and clicking "Log in" shows "Welcome back, tester!".
- AC2: The message appears without a page reload.

## PRACTICE-2: Login error message (should pass)

- AC1: Entering a wrong password shows "Invalid email or password."
- AC2: The password field is not shown in clear text.

## PRACTICE-3: Product prices (should fail)

- AC1: The products page lists a Putter at $199.
- AC2: The products page lists a Wedge at $159. (The site shows $149, so this should fail.)
- AC3: The products page lists a Headcover at $39.

## PRACTICE-4: Friendly homepage (ambiguous AC)

- AC1: The homepage feels welcoming.
- AC2: The "Shop products" button takes the user to the products page.

## PRACTICE-5: Back-end note (no UI effect)

- AC1: The site's data source is documented in the README. (No UI to screenshot; tests how the skill handles non-UI evidence.)
