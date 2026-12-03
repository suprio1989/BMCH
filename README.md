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
