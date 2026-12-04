# Registration: Current Implementation and Decisions

> **Audience:** AI agents and developers working on the registration flow.
> **Source of truth:** The code. This note was written from the code on 2026-12-03 (commit `27415fb`). If the code and this note disagree, trust the code and update this note.
> **Design intent:** See [registration-flow.md](registration-flow.md) for the overall plan. Section 8 records decisions that have been made but are not built yet. Section 9 lists questions that are still open.

## 0. Status at a Glance

| Step | Status |
|---|---|
| CMT import of accepted papers and author accounts | **Done** |
| Magic-link sign-in and self sign-up | **Done** (gated by `ALLOW_EXTERNAL_USER`) |
| Participant types (author/participant × student discount) | **Done** |
| Student / IE-student discount requests with admin review | **Done** |
| Billing addresses, with locking rules | **Done** |
| Presenter name on `user` (student: fixed before the discount request) | **Decided, not built** (section 8.1) |
| Rate recalculated on each new QR code (Early Bird cutoff) | **Decided, not built** (section 8.8) |
| Registration ticket (one or more papers, automatic rate) | **Decided, not built** (section 8.2). The `registration` table is a placeholder, and `/register` shows "Coming soon". |
| Admin settings page backed by a `setting` table | **Decided, not built** (section 8.4) |
| Import freeze date | **Decided, not built** (section 8.5) |
| Paper receipt option | **Decided, not built** (section 8.6) |
| Ticket locked once waiting for payment (cancel only) | **Decided, not built** (section 8.9) |
| Payment through the Eng CMU payment system (QR code and status checks) | **Designed, not built.** A few details still need confirming (section 9.5). |
| Receipt email from the payment system | **Not started** |
| Participant-only registration | **Not started** |
| Certificate download | **Future work** (section 10) |

---

## 1. Accounts and Authentication

**Files:** [src/lib/auth/create.ts](../src/lib/auth/create.ts), [src/lib/auth/server.ts](../src/lib/auth/server.ts), [src/lib/auth/pendingSignup.ts](../src/lib/auth/pendingSignup.ts), [src/actions/user/](../src/actions/user/), [src/utils/userProfile.ts](../src/utils/userProfile.ts), [src/middleware.ts](../src/middleware.ts)

- The app uses better-auth with the `admin` and `magicLink` plugins.
- **Accounts come from three places:**
  1. **Seed** ([src/db/seed.ts](../src/db/seed.ts)), mainly for admins.
  2. **CMT paper import.** These accounts get `participantType = 'author'` (see section 2).
  3. **Magic-link self sign-up.** These accounts get `participantType = 'participant'`, the default.
- **Password sign-up is disabled** (`emailAndPassword.disableSignUp: true`). Everyone signs in with a magic link first, which verifies their email. They can then set a password on `/user/password-setting`.
- **Magic link:** It expires after 5 minutes (`MAGIC_LINK_EXPIRES_S`). An email that has no account still gets a link, and clicking it creates a `participant` account.
- **Self sign-up flow:**
  1. The login form calls the `checkEmail` action to see whether the account exists.
  2. If the email is new, the form warns the user that a `participant` account will be created.
  3. The form then collects a name and an affiliation.
  4. `startSignup` stores the affiliation in `pending_signup`, one row per lowercased email, expiring with the link.
  5. The name travels inside the magic link.
  6. When the account is created, the `user.create.before` hook copies the affiliation onto it, and the `after` hook deletes the `pending_signup` row.
  7. The sign-up email shows the name and affiliation the account will get, so someone who did not ask for it can ignore it.
- **Name and affiliation cannot be changed by the user.** `/update-user` is in `disabledPaths`, and `participantType` and `affiliation` are `input: false`.
- **`ALLOW_EXTERNAL_USER` (env, "true" to enable):** When it is off, `/sign-in/magic-link` and `/magic-link/verify` are disabled for *everyone*, imported authors included, and `checkEmail` and `startSignup` return `SIGNUP_CLOSED`. This is the pre-launch switch. While it is off, nobody without a password can sign in.
- **Rate limits:** `checkEmail` and `startSignup` each allow 20 requests per IP per 10 minutes ([src/lib/rateLimit.ts](../src/lib/rateLimit.ts)).
- **Roles:** `user.role` is a comma-separated text field, and null means `user`. `admin` unlocks `/admin/*`. The middleware requires login for `/user/*` and `/register/*`.

## 2. CMT Import

**Files:** [src/lib/paper/cmt.ts](../src/lib/paper/cmt.ts) (parser), [src/lib/paper/import.ts](../src/lib/paper/import.ts) (plan and apply), [src/actions/paper/](../src/actions/paper/), admin UI at `/admin/papers/import`

- **Input:** The CMT "paper list" export. It has an `.xls` extension, but the content is SpreadsheetML XML. Columns are found by header name. The required columns are `Paper ID`, `Paper Title`, `Author Emails` and `Status`.
- **Accepted** means the status contains "accept", case-insensitive, so "Accept with Revision" counts. Other rows are ignored.
- **Preview before apply:** `previewImport` runs `planImport`, which only reads. `importPapers` runs `applyImport`. A file with zero accepted papers is refused, because it would deactivate every paper.
- **Papers:** `paper.id` is the CMT Paper ID, which stays stable across imports.
  - New papers are inserted and changed papers are updated.
  - Papers missing from the file are **soft-deactivated** (`is_active = false`), and they are reactivated if they come back.
  - The import is admin-triggered and replaces the previous state each time.
- **Authors (`paper_user`):**
  - For every paper in the file, the author rows are rewritten. Each row stores `paper_id`, `user_id`, `is_primary_contact` (the CMT `*`) and `author_order`.
  - Names and affiliations are **not** stored on `paper_user`; they come from `user`.
- **Accounts:**
  - An author email that has no account gets one through `auth.api.createUser`, with role `user`, no password, `emailVerified: false`, and the name and affiliation from CMT (from the first paper that lists the email).
  - **Existing accounts keep their own name and affiliation.** The import never overwrites them.
- **Type upgrade:** Every author in the file gets `participant*` changed to `author*`, and any student discount is kept (for example, `participant_student` becomes `author_student`). Nothing turns an author back into a participant, even if their paper is deactivated later.

## 3. Participant Types

**File:** [src/utils/participantType.ts](../src/utils/participantType.ts) (the `participant_type` enum on `user`)

A participant type has two parts: a **base** (`participant` or `author`) and an optional **student discount** (`student` or `student_ie`).

| Base | No discount | Student | CMU IE student |
|---|---|---|---|
| participant | `participant` | `participant_student` | `participant_student_ie` |
| author | `author` | `author_student` | `author_student_ie` |

- Sign-up or the import sets the base. An approved type-change request sets the discount, and the base is kept.
- **Only `author` can request a discount right now:** `DISCOUNT_ELIGIBLE_BASES = ['author']` in [src/utils/typeChangeRequest.ts](../src/utils/typeChangeRequest.ts). The `participant_student*` values already exist. To offer participants the discount, add `'participant'` to that list.
- There is no admin UI that edits `participantType` directly. It changes only through the import and through type-change approval.

## 4. Student Discount (Type-Change Requests)

**Files:** [src/lib/typeChange/policy.ts](../src/lib/typeChange/policy.ts) (rules), [src/lib/typeChange/requests.ts](../src/lib/typeChange/requests.ts) (submit and review), [src/lib/typeChange/evidence.ts](../src/lib/typeChange/evidence.ts), user page `/user/change-type`, admin page `/admin/type-change-requests`

- **The user submits:**
  - `requestedType`, which is `student` or `ie_student`.
  - An **evidence file**, such as an ID card. It must be 10 MB or smaller and be a JPEG, PNG, WebP or PDF. The type is detected from the file's bytes.
  - An optional comment of up to 1000 characters.
- **Rules (`evaluateTypeChangePermissions`).** All of these must pass:
  - The user's current type is an eligible base with no discount (`NOT_ELIGIBLE`).
  - The latest request is not `pending` (`ALREADY_PENDING`). A unique partial index also enforces one pending request per user.
  - The latest request is not `approved` (`ALREADY_APPROVED`). Once approved, a discount is final.
  - The user has **exactly one billing address** (`NO_BILLING_ADDRESS` / `TOO_MANY_BILLING_ADDRESSES`). That address is saved on the request as `billing_address_id`, and the admin checks that it **carries the student's name**, as the financial regulation requires.
- **The admin reviews:**
  - **Approve:** The type becomes `withStudentStatus(currentType, requestedType)`, in the same transaction. The base is read at approval time, so a participant who became an author while the request was pending ends up as `author_student*`.
  - **Reject:** A reviewer comment is **required**. The user may then submit a new request.
  - Only a pending request can be reviewed, so if two admins act at once, the second gets `NOT_PENDING`.
- **Evidence access:** The file is served at `/api/type-change-request/[id]/evidence`, only to the requester and to admins, with `no-store`. Both "not found" and "not yours" return 404.
- **Concurrency:** Submitting locks the user row (`FOR UPDATE`) and the user's addresses (`FOR SHARE`), so the address count cannot change during a submit.

## 5. Billing Addresses

**Files:** [src/lib/billing/policy.ts](../src/lib/billing/policy.ts) (rules), [src/lib/billing/addresses.ts](../src/lib/billing/addresses.ts) (CRUD), [src/utils/billingAddress.ts](../src/utils/billingAddress.ts) (limits and labels), user pages `/user/billing*`, admin page `/admin/billing-addresses` (read-only list)

- **Fields:**
  - Required: `name`, `address` (multi-line) and `phone`.
  - Optional: `affiliation`, `taxId` and `branch` (the Thai tax-invoice branch).
  - Each field has a maximum length (`BILLING_FIELD_MAX`). The tax ID and branch are not validated; getting them right is the user's responsibility.
- **The address row is the single source of truth.** Registrations and type-change requests *reference* it rather than copy it. That is why addresses that are in use are locked.
- **Limits on adding addresses:**
  - Normal users can have up to **5** (`BILLING_ADDRESS_LIMIT`).
  - Students can have only **1** (`STUDENT_BILLING_ADDRESS_LIMIT`). This applies to anyone with a student discount *or* a pending request.
  - Block reasons are `LIMIT_REACHED` and `STUDENT_LIMIT`. The check runs inside a transaction that locks the user row.
- **Edit/delete locks (`evaluateBillingPermissions`).** Each lock blocks both edit and delete, and it applies to admins too:
  - `IN_USE`: A registration references the address.
  - `UNDER_REVIEW`: A **pending** type-change request references it. A rejection removes this lock.
  - `DISCOUNT_VERIFIED`: An **approved** request references it. This lock is permanent.
- **Database backstops:** The foreign keys from `registration` and `type_change_request` to `billing_address` are `ON DELETE NO ACTION`. Deleting a referenced address fails and is reported as `LOCKED`.
- **Effect for students:** After approval, the student has exactly one billing address, in their own name, and it is permanently locked. This is how "the student billing name matches the ID and cannot change" is enforced.
- **For regular users,** the billing name can be anything, as designed.

## 6. Registration (Placeholder Only)

**Files:** [src/db/schema.ts](../src/db/schema.ts) (`registration`), [src/pages/register/index.astro](../src/pages/register/index.astro), [src/components/registration/PageRegister.astro](../src/components/registration/PageRegister.astro) (renders `ComingSoon`)

- The `registration` table currently has only `id`, `user_id`, `billing_address_id` (nullable) and timestamps.
- It exists only so that the billing `IN_USE` lock has something to check.
- It has **no** paper link, rate, status, payment reference, or receipt fields.
- No action creates registrations yet.

## 7. Published Rates (Public Page Only)

**File:** [src/components/site/PageRegistration.astro](../src/components/site/PageRegistration.astro). The rates are hard-coded in the page markup. They are **not yet in code or the database**.

| Type | Early Bird | Regular | Second paper |
|---|---|---|---|
| Faculty / General public | 4,000 THB | 4,500 THB | +500 THB |
| Student | 3,500 THB | 4,000 THB | +500 THB |
| CMU IE student | 3,500 THB for a quota of **one paper per student**, regardless of the period | | |

There are no Early Bird or Regular deadlines in the code yet. These rates should move into the `setting` table (section 8.4).

## 8. Decided, Not Built Yet

These decisions were made by the project owner on 2026-12-03. Build to these rules. Items marked **(proposal)** are implementation suggestions from this note, not decisions; confirm them with the owner before building.

### 8.1 Presenter Name

- A ticket with papers needs a **presenter name**. It is printed in the conference program and on the certificate.
- A **participant-only** ticket has no papers and no presenter name.
- **Regular accounts** enter the presenter name when they create a ticket with papers.
- **Student and IE-student accounts:**
  - The student enters the presenter name **before** submitting the student discount request.
  - The admin checks that the presenter name matches the uploaded ID, just as they check the billing address name.
  - After approval, the presenter name **cannot be changed**. Every ticket the student creates uses it.
- **Storage on the ticket:** Every ticket with papers stores its own presenter name, for all account types. The program and the certificate read it from the ticket.
- **Storage on the account (students only):** A new field, `user.presenterName`. It stays empty for regular accounts, which do not need one.
  - A discount request requires it (a new block reason, such as `NO_PRESENTER_NAME`).
  - It is locked while a request is pending and permanently after approval, following the billing address locks (`UNDER_REVIEW`, `DISCOUNT_VERIFIED`).
  - The admin sees it in the type-change review table.
  - When a student creates a ticket, it is copied onto the ticket, and the student cannot change it there.

### 8.2 Registration Ticket

- A **ticket** is one registration. There are two kinds:
  - **With papers:** It covers one or more papers, and it needs a presenter name and a billing address.
  - **Participant-only:** It has no papers and no presenter name. This is what general (non-author) accounts create. Authors can also buy one, for example to attend without presenting.
  - A ticket is always one kind or the other. It never mixes papers with participant-only.
- All papers on a ticket share **one presenter name and one billing address**. This prevents unrelated papers from being combined on one ticket.
- **Regular accounts:** The presenter name is entered on the ticket, and the billing address can be any of the user's addresses (up to 5). Who pays does not matter, because the rate is the same.
- **Student and IE-student accounts:** The presenter name and billing address are both fixed. They are the ones the admin verified (section 8.1 and section 5).
- **Who can create a ticket:** Anyone with an account.
- **Who can add a paper:** Only an author of that paper, and only to their own ticket.
- **A paper can be on only one live ticket.** A paper cannot be added to a ticket if it is already on another ticket that is pending or complete, whether paid or not.
  - This is enforced **in the database**, for example with a `registration_paper` join table and a unique partial index on `paper_id` for live tickets.
  - When a ticket is **cancelled or expired**, its papers are released, and any author of those papers can then add them to a new ticket.
- **Visibility for authors:** Every author can see their papers, each paper's registration status, and who is registering it.
- **Rate:** The base rate for the ticket creator's account type, plus the second-paper fee for each extra paper (section 8.3). The co-authors' account types do not matter: a regular author who registers a paper co-written with a student pays the regular rate. See section 8.8 for when the rate is set.

### 8.3 Second-Paper Fee

- Every extra paper on a ticket adds **+500 THB, for every account type**. This includes IE students: their quota is one paper at 3,500, and each extra paper adds 500.
- Store the fee **separately for each account type** in settings anyway, even though all are 500 today, so they can differ later.

### 8.4 Admin Settings Page

- Add an admin page that edits conference variables. The values are stored in a new **`setting` table** in the database, not in code or env.
- Values to store include:
  - The base rate for each account type and period (Early Bird and Regular).
  - The second-paper fee for each account type.
  - The Early Bird cutoff date.
  - The registration open date and the import freeze date (section 8.5).
- **Not a setting:** `DISCOUNT_ELIGIBLE_BASES` (which bases can request a student discount) stays in code. It is not safe for an admin to switch it back and forth.

### 8.5 Import Freeze

- Once registration opens, paper status must not change, so that tickets never point to papers that later become inactive.
- Add a setting for the date after which the CMT import is blocked. `previewImport` and `importPapers` must refuse to run after that date.

### 8.6 Paper Receipt

- During registration, the user can ask for a paper receipt. Staff handle these requests manually.
- **(proposal)** Add a `wantsPaperReceipt` flag on the ticket, a mailing address if needed, and an admin list of tickets that requested one.

### 8.7 Confirmed as They Are Today

- Non-students may bill a ticket to any of their billing addresses.
- `ALLOW_EXTERNAL_USER` stays a single switch. Imported authors cannot sign in while it is off, which is acceptable.
- Only authors can request a student discount. General participants always pay the general rate.

### 8.8 When the Rate Is Set (Early Bird Cutoff)

- The rate, including Early Bird vs. Regular, is calculated when the ticket is **created or updated**.
- A payment QR code expires after a limited time (around a couple of hours). If the user doesn't pay in time, they must request a new QR code, and **the rate is calculated again at that point**.
- This stops users from creating a ticket early to lock in the Early Bird rate and paying later.

### 8.9 Locked While Waiting for Payment

- Once a ticket is waiting for payment, it **cannot be edited**. The user can only cancel it.
- The payment API cannot cancel a QR code, so **a QR code stays payable until its original expiry time**, even after the ticket is cancelled. Section 9.1 covers the consequences.

## 9. Still Open: Payment Integration

**API guide:** [API_Payment_V2_Engineering_CMU_Guide.pdf](API_Payment_V2_Engineering_CMU_Guide.pdf) (Eng CMU Payment API V2, in Thai).

### 9.1 What the API Provides

| Step | Endpoint | Sends | Returns |
|---|---|---|---|
| 1. Register the payer | `POST https://payment.eng.cmu.ac.th/api/customer/create.php` | `project_token`, `taxpayer`, `cost`, `cust_name`, `cust_phone`, `cust_email`, `cust_department`, `cust_name2`, `cust_address` | `ref2`, `token`, `project_refno` |
| 2. Create a QR code | `POST https://payapi.eng.cmu.ac.th/api/payment/create` | `apptoken`, `ref1`, `ref2`, `amount` (2 decimal places), `expiryDate` (`Y-m-d H:i:s`), `numberOfTimes` (1) | `qrImage` (base64), `expire_at` |
| 3. Check the status | `GET https://payapi.eng.cmu.ac.th/api/payment/status?ref2=` | `ref2` | `payment_status`, `amount`, `expire_at`, `paid_at` |

- **Credentials:** `project_token`, `apptoken` and `ref1` are issued by the payment team. Keep them on the server, in env.
- **Hosted payment page:** Instead of showing `qrImage` ourselves, we can link to `https://payapi.eng.cmu.ac.th/payment/qr?ref2=…`.
- **No cancel endpoint**, so a QR code cannot be withdrawn.
- **No callback is documented.** The payment system does not notify us when someone pays, so our system has to check the status itself.
- **Status values** (confirmed by the admin): `PENDING`, `PAID` and `EXPIRED`. An unknown `ref2` returns `status: "not_found"`.
- **Expired QR codes cannot be paid.** The bank rejects them. The payment system marks a QR code `EXPIRED` lazily, only when its status is checked or a new QR code is requested.
- **Timezone:** `expiryDate` is read as Asia/Bangkok. `expire_at` in responses is Bangkok local time with no offset, so parse it as `+07:00`.
- **Receipt name:** The receipt prints a single name. It is `cust_name2` if that is set, and `cust_name` otherwise. `cust_name` is required, and `cust_name2` is optional.
- **Receipt email:** After the payment is processed, the payment system creates the receipt and emails it to `cust_email`.
- **Reusing `ref2`:** Calling `payment/create` again with the same `ref2` returns the same QR code if it is still live, reports `paid` if it has been paid, or creates a new QR code and updates the record if it has expired.
- **Rate limit:** 60 requests per minute.

### 9.2 Proposed Design (Not Decided)

- **Status checks:** The worker checks every open `ref2` regularly, and the app also checks when the user opens the ticket page.
  - All calls to the payment system must stay under **60 requests per minute in total**, including creating customers and QR codes. The worker should use one shared limiter, for example about 40 status checks per minute, which leaves room for creates.
  - With many open tickets, each ticket is checked less often (for example, 100 open tickets means each is checked about every 2–3 minutes). This is acceptable, because the ticket only needs to be confirmed eventually.
  - User-triggered checks are throttled per ticket, for example once every 30 seconds.
- **One `ref2` and one QR code per ticket.** Each new ticket calls `customer/create` to get a new `ref2`, then `payment/create` once. `ref2` is never reused across tickets, which matches the decision that an expired ticket is finished (section 9.3).
  - Retrying `payment/create` with the same `ref2` is safe, because a live QR code is returned unchanged. Use this if our request fails before we save the response.
  - Send the same value for `cost` (step 1) and `amount` (step 2).
- **Papers are released only after the QR code has expired**, plus a short grace period, and a final status check shows it unpaid. This prevents the same paper from being paid for twice: author A cancels, author B registers the paper, and then A pays the old QR code anyway.
- **Ticket states:**

  | State | Meaning | Holds the papers? |
  |---|---|---|
  | `awaiting_payment` | The QR code is live. The ticket cannot be edited, only cancelled. | Yes |
  | `cancel_requested` | The user cancelled, but the QR code is still live and still being checked. If it is paid, the ticket becomes `paid`. | Yes |
  | `paid` | A status check returned paid. | Yes |
  | `expired` / `cancelled` | The QR code expired unpaid (confirmed by a final check). | No. The papers are released. |

- **Expiry check:** After `expire_at` plus a short grace period, the worker makes a final status check. `EXPIRED` closes the ticket and releases its papers. `PAID` makes it `paid`. If the payment system still says `PENDING`, check again until it gives a final answer.
- **Late payment:** The bank rejects expired QR codes, so this should not happen. As a safety net, if a closed ticket's `ref2` ever shows `PAID`, flag it for an admin to handle manually.
- **QR lifetime:** A setting. The committee decides the value, which is expected to be a few hours at most. It decides how long papers stay locked after a cancellation.
- **Billing address to API fields:**

  | Our billing address | API field |
  |---|---|
  | `name` | `cust_name` |
  | `affiliation` | `cust_department` |
  | `taxId` | `taxpayer` |
  | `address` | `cust_address` |
  | `phone` | `cust_phone` |
  | the account email | `cust_email` (the receipt is emailed here) |
  | not sent | `cust_name2`. It would replace `cust_name` on the receipt, and it is meant for projects where the contact person and the receipt name differ. Our billing `name` already is the receipt name. |
  | `branch` | Appended to `cust_address`, because the API has no branch field. **Finance must confirm that this format is acceptable.** |

### 9.3 Questions for the Project Owner

1. ~~Renewing an expired QR code~~ **Decided 2026-12-03:** An expired ticket is finished. The user creates a new ticket, which gets a new rate (section 8.8). A QR code is never renewed on the same ticket.
   - **Optional, low priority:** A "copy into a new ticket" button that pre-fills the presenter name and papers. It saves little typing, because billing addresses are already saved, so it may not be worth building.
2. **QR lifetime: waiting for the committee.** The owner expects a few hours at most. Make it a setting (section 8.4).
3. ~~Early Bird across the cutoff~~ **Decided 2026-12-03:** A QR code issued before the cutoff keeps its Early Bird amount, even if it is paid after the cutoff. Because the QR lifetime is only a few hours, the overlap is small.
   - **Audit requirement:** Store the time each QR code was requested, together with its amount and `ref2`. This record shows that the rate was correct when the QR code was issued.

### 9.4 Questions to the Payment-Gateway Admin

Sent 2026-12-03, answered 2026-12-04. The answers are recorded in sections 9.1 and 9.2.

| # | Question | Answer |
|---|---|---|
| 1 | Do `cust_name` and `cust_name2` both appear on the receipt? | No. Only one name is printed: `cust_name2` if set, otherwise `cust_name`. `cust_name` is required. |
| 2 | What `payment_status` values exist? | `PENDING`, `PAID` and `EXPIRED`. An unknown `ref2` returns `status: "not_found"`. |
| 3 | Which timezone does `expiryDate` use? | Asia/Bangkok. `expire_at` is returned in local time without an offset. |
| 4 | Can an existing `ref2` be reused for a new QR code? | Yes. A live QR code is returned unchanged, a paid one reports `paid`, and an expired one is replaced with a new QR code. We still use a new `ref2` for each ticket. |
| 5 | Is there a sandbox? | **Not answered.** |
| 6 | Can an expired QR code be paid? | No. The bank rejects it, and the system marks it `EXPIRED` when it is checked. |
| 7 | Is the receipt emailed automatically? | Yes, to `cust_email`, after the payment is processed. |
| 8 | Where does the branch go? | There is no branch field. It can be appended to `cust_address`, but finance should confirm the format. |
| 9 | Rate limit, and is there a webhook? | 60 requests per minute. **The webhook part was not answered.** Assume there is none. |
| 10 | Must `cost` match `amount`, and what happens to an old QR code when a new amount is used? | **Not answered.** Avoided by design: one `ref2` per ticket, and the same value for both. |

### 9.5 Still to Confirm

1. **Sandbox:** Is there a test environment? If not, plan a small real payment (for example, 1.00 THB) on a test project.
2. **Branch format:** Ask finance whether appending the branch to `cust_address` is acceptable on the receipt.
3. **Rate-limit scope:** Is the 60-per-minute limit per project token, per IP address, or shared across both hosts (`payment.eng.cmu.ac.th` and `payapi.eng.cmu.ac.th`)? Until this is known, assume one shared limit.
4. **`taxpayer`:** Is it required? Many payers will have no tax ID. Confirm whether it can be sent empty.

## 10. Future Work

- **Certificate download.** Not designed yet. The certificate will use the ticket's presenter name (section 8.1). Decide who gets one (the presenter only, or every author), when it becomes available (after payment, or after the conference), and what format it uses.

## 11. Conventions to Follow When Extending

- **Policy pattern:** Rules live in one `policy.ts` per domain, with a pure `evaluate*(ctx)` function and `load*Context(db, …)` loaders. Pages use the policy to render, and the write transaction calls it **again** to enforce it, with row locks. Block and lock reasons are string enums in `src/utils/*` with Thai and English labels, and they are sent to the browser as `ActionError` messages.
- **Client-safe utils:** Files in `src/utils/` must not import the database, because Vue components import them.
- **Reference, don't copy:** Billing data is referenced by foreign key and locked when used. A new `registration` foreign key to `billing_address` should be `ON DELETE NO ACTION`, and the billing policy's `registrationCount` already handles it.
- **i18n:** Every page exists under `/` (Thai) and `/en/`, and page components take a `locale` prop.
- **Migrations:** Drizzle, in `src/db/migration/`.
