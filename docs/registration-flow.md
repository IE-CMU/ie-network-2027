# Registration Flow: Design Decisions

## 1. Pre-import from CMT
- **Author accounts:** Every author email in CMT gets an account automatically. Authors sign in with a magic link, so they don't need a password.
- **Accepted submissions:** Accepted papers are imported and linked to their authors.

## 2. Student / IE Student Status
- After signing in, an author can ask to have their account set to **Student** or **IE Student**, which gives a lower registration rate.
- An admin reviews and approves each request.

## 3. Billing Address
| Account type | Billing name |
|---|---|
| Regular | Any name |
| Student / IE Student | Must match the name on the student ID. The author enters it before requesting student status, and it **cannot be changed** afterward. |

## 4. Registration
- The author creates a registration for a specific accepted paper.
- **One registration per paper** is enforced.
- The rate is set automatically from the account type.
- **Student / IE Student:** The locked student billing address is required.
- **Other accounts:** Any billing address is allowed, and the price is the same.
- **Why:** This stops someone, such as an advisor, from getting the student rate by having a student pay on their behalf.

## 5. Payment
- The system asks the **Engineering CMU Payment System** for a QR code.
- The author scans and pays. The payment system then notifies our system, and the registration is confirmed automatically.

## 6. Receipt
- The Eng CMU Payment System emails the receipt to the author.
- Paper receipt: The author can request one during registration, and we handle it manually.

## Note: General (Non-Author) Accounts
- Anyone can create an account. Accounts that are not from CMT are **General** accounts.
- General accounts can only make a **participant-only** registration, with no link to a paper.
