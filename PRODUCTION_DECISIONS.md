# ThreadWorks MVP — production decisions and open items

This lists what still needs an owner decision or a Cloud change. Nothing here is presented as finished.

## A. Backend changes needed (use the Cloud migration workflow; I could not apply or test them)

1. **Private shop fields are readable by any signed-in user.** `tailor_profiles` grants `SELECT` on every column to `authenticated`, and the row policy allows any approved shop. A signed-in customer can therefore read `private_address`, `contact_phone`, `contact_email`, `review_reason` through the API. The UI never requests them for non-owners, but the API allows it. Fix: replace the table-wide grant with a column grant (owner/admin read the private columns through a security-definer function or view).
2. **Tailors can link any account to a customer record.** `customers` allows `INSERT/UPDATE` of every column, including `linked_user_id`. A tailor could attach an arbitrary user to a record and make `can_share_measurement` pass. Fix: remove `linked_user_id` from the insert/update column grants. Linking must only come from `accept_booking_request` or a future invitation function. The UI does not expose linking.
3. **Tailors can approve price changes offline even for customers who have accounts.** `decide_order_price` lets the tailor record an offline approval whatever the customer's account status. The UI only offers this for manual (unlinked) customers. Tighten the function to match.
4. **No audit row when a report is resolved or dismissed.** `review_disputes` is updated directly. Hiding a review is audited (`moderate_review`); dismissing a report is not. Add a function that writes `admin_actions`.
5. **Date changes are not recorded in a table.** The UI logs each change as a dated line in `orders.notes`. Add an immutable `order_date_changes` table.
6. **Tailors cannot see a customer's name on a pending request** (`profiles` is self-read only). The name appears once the request is accepted. Decide whether to expose a display name at request time.
7. **Tailors cannot withdraw a pending price proposal**, and cannot decline one for a customer with an account (by design in the function). Add a withdraw action.
8. **Public portfolio images are not shown.** Storage is owner-only (migration 0015). Showing them publicly needs a narrowly scoped, short-lived delivery function that checks approved + published + file belongs to the listing. Not built.
9. **Public phone and shop "checked" mark are only visible to signed-in users**, because the anonymous column grant excludes `public_contact_phone`, `shop_reviewed_at`, `phone_verified_at`.
10. **No scheduled job for due-soon/overdue notifications.** Due-soon and overdue are shown in the app (Karachi calendar day, due soon = today to +3 days) but nothing pushes a notification. There is also no table showing failed delivery.
11. **No customer invitation/linking flow or throttling** (the spec mentions throttling). Not built; customers link only through an accepted booking request.
12. **Storage buckets** `tailor-portfolio` and `booking-references` are referenced by policies. I could not confirm they exist in Cloud.
13. **Reviews start as `pending`** and need admin approval (Reports page). The public rating average is computed from the reviews RLS lets the viewer read, so a reviewer, shop owner or admin may see unapproved reviews in their own average.
14. **First administrator** must be granted in the database by hand (no UI by design).

## B. Owner decisions (secure non-production defaults used)

| Topic | Default in the app | Decision needed |
|---|---|---|
| Data retention after deletion request | Request is recorded and the shop is unpublished; nothing is deleted automatically | What is kept, anonymised, and for how long |
| Address visibility | Private address never shown; public address text only if the shop types it | Whether any address/map is public by default |
| Price approval for customers without accounts | Tailor records method + note as an attestation | Whether that is acceptable evidence |
| Measurement warning ranges | Warn only where a template field has a min/max; no global ranges | Ranges per garment/field |
| Edits after approval | Shop can edit profile fields after approval without re-review | Whether material edits need re-review |
| Invitation throttling | Not built | Limits and channel |
| Backups | Not configured by the app | Backup schedule, restore test, owner |
| Google sign-in | Email + password only | Whether to enable Google in Cloud |
| Weekday numbering in `shop_hours` | 0 = Sunday | Confirm the convention |

## C. Not verified against Cloud

I had no access to the Cloud project from my environment (network egress to it is blocked, and there are no test accounts). So these were **not** exercised end to end: sign-up and sign-in, onboarding, shop profile save, request → accept → order, payments, measurements, sharing, reviews, admin decisions, file upload/signed URLs, and the Tailor A / Customer A / non-admin isolation checks. Those depend on the existing RLS, which I read but did not run. Run the checklist in the hand-off notes against Cloud with at least two tailor accounts, two customer accounts and one admin.
