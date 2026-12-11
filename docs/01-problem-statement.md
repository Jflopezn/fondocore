# Problem Statement: FondoCore

**Date:** 2026-12-10
**Author:** Julián Felipe López Narváez
**Status:** Draft

> **Note:** The client, Fondo Ejemplo, is fictional. Its situation is based on how
> Colombian employee funds commonly operate. All data in this project is fake.

---

## 1. Summary

Fondo Ejemplo manages its members' savings and loans in spreadsheets that are filled in by hand,
which causes errors, slow answers to members, long loan approvals, and no record of who changed what.

---

## 2. Background

Fondo Ejemplo is an employee fund for a company with 350 employees; 280 of them are members.
Members save 5% of their salary every month through payroll deduction and can borrow up to
three times their savings. The fund is run by two people: a manager and an assistant.
A board approves loans.

---

## 3. The Problem

- **Manual data entry:** every month the assistant copies each member's deduction from the
  company's payroll file into a spreadsheet by hand. A few times a year, a typing error puts
  money in the wrong member's account.
- **No self-service information:** members must email or message the staff to learn their
  balance or what they still owe, and wait 1–2 days for an answer.
- **Slow loan approvals:** loan requests are paper forms reviewed in a monthly board meeting,
  so a member with an urgent need can wait up to 4 weeks.
- **No change history:** the spreadsheet does not record who changed a balance, when, or why.
  When an auditor asked, nobody could answer.

**Root causes:** manual re-typing of data that already exists in the payroll file; a tool that
keeps no history; and an approval process tied to a monthly meeting.

---

## 4. Who Is Affected

| Group | How they are affected |
|---|---|
| Members (280) | Wait 1–2 days for basic information and up to 4 weeks for a loan; risk of errors in their account |
| Staff (2) | Spend most of their time typing and answering routine questions |
| Board | Reviews loans only once a month, with no quick view of each member's situation |
| Auditors | Cannot trace changes to balances |

---

## 5. Impact

- **Time:** staff time goes to data entry and routine questions instead of serving members.
- **Accuracy:** errors in members' accounts can go unnoticed.
- **Trust and compliance:** without a change history, the fund cannot explain its own records.
- **Risk if nothing changes:** members may lose trust in the fund, and participation may drop.

---

## 6. Scope

**In scope:** member savings, loan requests and approvals, balance and debt inquiries, and a
complete history of every change to a member's money.

**Out of scope:** the company's payroll process itself; tax and regulatory reporting; other fund
services such as welfare aid and partner discounts.

**Constraint:** monthly deductions arrive in the payroll file the company already produces.

---

## 7. Success Criteria

1. A member can see their current savings balance and remaining debt at any time, without
   contacting staff.
2. Monthly deductions are recorded without retyping them by hand; misallocated deductions drop to zero.
3. A loan request can be decided within 5 business days (today: up to 4 weeks).
4. For any change to a balance, the fund can show who made it, when, and why.