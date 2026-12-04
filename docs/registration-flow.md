# Registration Flow: Design Decisions

## 1. Import from CMT
- **Author accounts:** Every author email in CMT gets an account automatically. Authors sign in with a magic link sent to their email.
- **Accepted papers:** Accepted papers are imported and linked to their authors.
- **Import freeze:** After a set date, imports are blocked, so paper status cannot change once registration is open.

## 2. Student / IE Student Status
- An author can ask for **Student** or **IE Student** status, which gives a lower registration rate.
- Before asking, the student must enter:
  - **one billing address in their own name**, and
  - their **presenter name** (used in the program and on the certificate).
- The student uploads their student ID. An admin checks that both names match the ID, then approves or rejects the request.
- After approval, the billing address and presenter name **cannot be changed**.

## 3. Billing Address
- **Regular accounts:** Up to 5 addresses, with any name. Who pays does not matter, because the price is the same.
- **Student accounts:** Exactly one address, in the student's name, which is locked after approval.

## 4. Registration Ticket
- A ticket can cover **one or more papers**. All papers on a ticket share **one presenter name and one billing address**.
- **Who registers:** Anyone can create a ticket, but you can add only papers you are an author of. Any author of a paper can register it.
- **One ticket per paper:** A paper already on an active ticket, paid or unpaid, cannot be added to another ticket.
- **Regular accounts** enter the presenter name and choose a billing address. **Student accounts** use their approved name and address.
- **Rate:**
  - It depends on the account type of the person who creates the ticket, not their co-authors.
  - Each extra paper costs **+500 THB**, for every account type.
- **Participant-only tickets:** They have no papers and no presenter name. Anyone can buy one, including authors who want to attend without presenting.
- Co-authors can see their papers' registration status and who registered them.

## 5. Payment
- Once a ticket is created, the system gets a **payment QR code** from the Eng CMU Payment System. The QR code is valid for **a few hours**; the committee will set the exact time.
- While a ticket is waiting for payment, **it cannot be edited. It can only be cancelled.**
- **Rate and Early Bird:** The rate is fixed when the QR code is issued. A QR code issued before the Early Bird cutoff keeps the Early Bird price, even if it is paid shortly after the cutoff. We keep a record of when each QR code was issued.
- **After payment:** Our system checks the payment status and confirms the ticket.
- **Unpaid or cancelled tickets:** A QR code cannot be cancelled, so its papers stay held until the QR code expires. After that, the ticket is closed, and any author can register those papers on a new ticket.

## 6. Receipt
- The Eng CMU Payment System emails the receipt to the author.
- If an author needs a **paper receipt**, they can ask for one during registration, and we handle it manually.

## 7. Admin Settings
Rates, the Early Bird cutoff, the registration and import-freeze dates, and the QR validity time are kept on an admin settings page, so they can be changed without code changes.

## Still Pending
- **QR validity time:** to be decided by the committee.
- **Payment system details:** The payment-gateway admin has answered most of our questions. We still need to confirm whether a test environment exists, and finance needs to confirm how the company branch should appear on the receipt.
- **Certificate download:** planned for the future, not yet designed.
