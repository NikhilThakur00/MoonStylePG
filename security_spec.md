# Security Specification — Moonstyle Luxary PG

## 1. Data Invariants
1. **Default Deny**: Any path not explicitly permitted is denied (`read, write: if false`).
2. **Admin-Only PII Isolation**: `/enquiries/{enquiryId}` contains applicant names and phone numbers. Public visitors may ONLY `create` a new enquiry with `status == 'New'` and `createdAt == request.time`. Only verified administrators (`isAdmin()`) may `get`, `list`, `update`, or `delete` enquiries.
3. **Verified Admin Gate**: Admin identity requires `request.auth != null` AND either:
   - `request.auth.token.email_verified == true && request.auth.token.email in ['moonstyleluxarypg@gmail.com', 'nicks.anu07@gmail.com']` (bootstrapped owners), OR
   - an existing document at `/admins/$(request.auth.uid)`.
4. **No Self-Assigned Admin Roles**: Non-admins cannot create, modify, or delete `/admins/{adminId}` documents.
5. **Public Catalog Read-Only**: `/rooms`, `/gallery`, `/config/content`, and `/config/settings` are publicly readable (no private secrets stored in them) and writable ONLY by verified admins.
6. **Strict Schema & Size Validation**: Every write checks `hasAll` + `hasOnly`, data types, string lengths, numeric ranges, array size caps, regex patterns for IDs/phones/dates, and server timestamps (`request.time`).
7. **Immutable Fields**: `createdAt` on `/enquiries`, `/residents`, and `/gallery` cannot be altered after creation.
8. **Admin-Only Resident Ledger**: `/residents/{residentId}` stores active resident phone numbers, deposit amounts, and rent dates. All operations (`get`, `list`, `create`, `update`, `delete`) require verified `isAdmin()`. Website enquiries auto-add to `/residents` strictly when converted by an admin.

## 2. The "Dirty Dozen" Attack Payloads (All Must Return PERMISSION_DENIED)
1. **Unauthenticated read of enquiries**: `GET /enquiries/enq-101` (no auth) -> DENIED.
2. **Non-admin list of enquiries**: `LIST /enquiries` as `random@example.com` -> DENIED.
3. **Email spoofing attack**: `GET /enquiries/enq-101` with `email: 'nicks.anu07@gmail.com'` and `email_verified: false` -> DENIED.
4. **Self-assign admin role**: `CREATE /admins/{uid}` as non-admin with `{ email: 'attacker@x.com', role: 'admin', addedAt: NOW }` -> DENIED.
5. **Status shortcut on public enquiry create**: `CREATE /enquiries/test1` with `status: 'Converted'` -> DENIED.
6. **Shadow field injection on enquiry create**: `CREATE /enquiries/test2` with extra field `isAdmin: true` -> DENIED.
7. **Client-forged timestamp on enquiry create**: `CREATE /enquiries/test3` with `createdAt: '2020-01-01T00:00:00Z'` -> DENIED.
8. **ID poisoning attack**: `CREATE /rooms/<150-char string with spaces>` -> DENIED.
9. **Non-admin room price tampering**: `UPDATE /rooms/room-single` with `{ monthlyRent: 1 }` as regular signed-in user -> DENIED.
10. **Negative rent poisoning**: `UPDATE /rooms/room-single` as admin with `{ monthlyRent: -500 }` -> DENIED.
11. **Oversized notes DoS**: `CREATE /enquiries/test4` with `notes` of 1,000 characters -> DENIED.
12. **Immutable createdAt tampering**: `UPDATE /enquiries/enq-101` as admin modifying `createdAt` -> DENIED.
