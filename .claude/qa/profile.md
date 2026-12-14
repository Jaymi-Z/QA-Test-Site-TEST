---
schema_version: 1
repo: Jaymi-Z/QA-Test-Site-TEST
slate_project: PRACTICE
environments:
  pr: none
  stage:
    us-en: https://jaymi-z.github.io/QA-Test-Site-TEST/
---

# Repo QA Profile: QA-Test-Site-TEST

Practice repo for testing the QA skill. Not a real product.

## Regions and locales

- us-en only.

## Test accounts

References only, never values.

- `PRACTICE_TESTER`: the login test user. The credentials are in the page's practice script and in the analyst's secrets store under this name.

## Smoke paths

- `/` loads and shows the heading "QA Test Site" and a "Shop products" button.
- `/login.html` shows the login form.
- `/products.html` lists three products.

## Known quirks

- There is no PR environment. Pull requests only change files; test on the stage URL after merge.
- Login is a client-side fake. A wrong password shows "Invalid email or password." and nothing else happens.

## Extra checks

- Every page has the same three nav links: Home, Login, Products.

## Exceptions

None.
