# BMCH Procurement Desk

A lightweight browser prototype for the BMCH purchase workflow.

## Open it

Open `index.html` in a modern browser. No dependencies or build step are needed. Master Admin can create additional logins and assign roles in **User Management**.

## Workflow

1. **Store In Charge** creates a work order with item, supplier, quantity, item rate, and CGST/SGST percentage rates. The form calculates each tax and sets the total to quantity × item rate + CGST + SGST; the allotment balance check uses that tax-inclusive total.
2. Store records the delivered quantity, supplier invoice, and GRN. The order becomes visible to Accounts.
3. **Accounts Officer** reviews the received order and bill and records a payment reference and date. Partial payments remain in processing; full payments are marked paid.
4. **Master Admin** can switch between the role workspaces, manage work orders and logins, view all activity, and export the register.

The prototype saves records in browser local storage and includes sample orders. Use **Export CSV** to download the register.

## Security status

This version is a browser prototype and is not safe to expose as a live public website. Passwords, role assignments, and business records are present in client-side code or browser storage; a user can inspect or change them. An inactivity timeout reduces risk on an unattended screen, but it does not make client-side permissions secure.

## Before real use

This is a front-end prototype: demo passwords and records are stored in browser local storage, which is not secure or shared between users. A production deployment needs a shared database, server-side authentication and role checks, protected password storage, approval rules, secure audit logging, backups, and deployment on an approved internal host. Confirm the institution's procurement and payment approval requirements before implementing them.

## Growth and performance

The interface, styles, and application logic are separated into `index.html`, `styles.css`, and `app.js`. Large work order, GRN, bill, print, and stock registers paginate in batches of 50 rows so the browser lays out a smaller table at a time. Search remains available across the full register.

Records are still stored as one JSON value in this browser’s local storage. That storage is synchronous, limited, and not shared across users or devices. Pagination reduces table rendering work, but long-term multi-user use still needs a server-side database and API; local storage should not be treated as an unlimited records store.

## Audit trail

Audit events include a timestamp, actor name and login, actor role, workspace role, event category, linked record reference when present, and action details. The history can be searched and exported to CSV. Because this prototype keeps the audit log in browser local storage, it is not tamper-proof; a production audit record needs server-side append-only storage and access controls.
