# Privacy Policy (draft)

> Draft for a student project. Statements marked **[VERIFY]** must be checked against the real
> implementation before publishing. Do not claim a measure that is not implemented.

## 1. Data we collect

| Data | Why | Who can see it |
|------|-----|----------------|
| Name, email, password (hashed) | Account and login | Account owner, administrators |
| Delivery address, phone | Order delivery | Account owner, administrators |
| Help request details (child's clothing needs; no medical records) | Show a need to sponsors | Shown publicly **[VERIFY: what is shown]**; sensitive fields hidden |
| Donation / sponsorship records | Track donation progress | Donor, recipient family, administrators |

We collect only what is needed to provide these services.

## 2. Children's data
Help requests concern children. Do not post a child's full name, photo, school or exact address.
Use first names or initials only **[VERIFY]**.

## 3. How data is protected
- Passwords stored hashed (Django default password hashing) **[VERIFY]**.
- HTTPS in production **[VERIFY]**.
- Role-based access: users see only their own orders and requests **[VERIFY]**.
- Secrets (`SECRET_KEY`, database passwords) are in environment variables, never in the repository.

## 4. Sharing
We do not sell personal data. Data is shared only as needed for a sponsorship or order.
Payments, if any, go through a third-party provider **[VERIFY or remove]**.

## 5. Your rights
You can request access, correction or deletion of your data at **[REPLACE: contact email]**.

## 6. Retention
Account data is kept while the account is active and deleted on request **[VERIFY]**.

## 7. Changes
Updates to this policy are published in this repository.
