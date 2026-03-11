<!-- Sanitized example from production use. Replace system-specific details with your own. -->

# Onboarding a New Employee — IT Setup

---

## Objective

Configure IT systems for a new employee after receiving a new hire ticket from HR. This covers creating the employee's Active Directory account, assigning them to the correct AD groups, and updating their ERP system records with their new institutional email address and login credentials.

---

## Prerequisites

Before IT receives the new hire ticket, HR is responsible for creating the following records in the ERP system:

- PER (Personnel Entry) person record
- Staff record (STF)
- SEC (Security Operator Definition) record
- RPA (Role Permission Assignment) record
- All other records related to the employee's position and permissions

IT should not begin this process until the HR ticket is received confirming those records are in place.

**Access required by the IT operator performing this procedure:**

- RDP access to YOURDC-01 (Active Directory Users and Computers)
- ERP system UI access (`your-erp.example.com/UI/` — requires network or VPN)
- Access to the IT Documents shared drive (`/Volumes/Shared/IT Documents/`)
- RDP access to the Phonebook web server (server name TBD — see Step 6)

---

## HR Ticket Reference

HR new hire tickets include the following fields. Reference this information throughout the procedure.

| Field | Example |
|---|---|
| First Name, Last Name | Jane Smith |
| Official Title | Adjunct Business Administration |
| Type | Adjunct |
| Employee ID | 59824 |
| Terminal Degree | Master's |
| Department | Business Administration |
| Direct Supervisor | [Supervisor Name] |
| Starting Date | 1/15/26 |
| Cell Phone Number | 555-867-5309 |
| Office Number | (555) 123-XXXX |
| Personal Email Address | janesmith44@gmail.com |
| Birth Date | 8/7/85 |

[[Example HR new hire ticket as received]]

---

## Procedure

### Step 1 — Determine the Employee's Username and Email Address

Before creating the AD account, establish the employee's institutional email address and username. These must be determined and verified for conflicts before proceeding.

**Standard format:**

> First initial + last name + @example.org

Examples:
- John Smith → `jsmith@example.org`
- Jane Smith → `jsmith@example.org`

**Exceptions (at IT Director's discretion):**

Exceptions to the standard format may be necessary in the following cases:

- **Employee uses a different name:** If the employee is known by a name other than their legal first name, a different prefix may be appropriate. Example: Jerome Sanders goes by "JC Sanders" and has the address `jcsanders@example.org`.
- **Duplicate username:** If the standard format is already taken, append a number. Example: Two employees named David Smith — one has `dsmith@example.org`, the other has `dsmith1@example.org`.

⚠️ **Always check Active Directory for conflicts before finalizing the username.** Search for the proposed username in Active Directory Users and Computers (YOURDC-01) before proceeding. If a conflict exists, determine the appropriate exception and note it for the record.

[[AD search showing a username conflict check]]

---

### Step 2 — Create the Active Directory Account

1. RDP to **YOURDC-01**
2. Open **Active Directory Users and Computers**
3. Locate an existing employee in the same role or department as the new employee — this is the account you will duplicate. The goal is to copy an account that already belongs to all the correct AD groups for that role.

   [[Active Directory Users and Computers with an employee record selected]]

4. Right-click the existing employee's account and select **Copy**
5. Fill in the new employee's information:
   - **First name / Last name** — from the HR ticket
   - **Full name / Display name** — `First Last` (e.g., `Jane Smith`)
   - **User logon name** — the username determined in Step 1 (e.g., `jsmith`)
   - **Title** — from the HR ticket (Official Title)
   - **Department** — from the HR ticket

   [[New Object dialog with employee fields filled in]]

6. Set the temporary password using the following format:

   > `Example.Org@mmddyyyy`

   Where `mmddyyyy` is the employee's **date of birth** from the HR ticket.

   Example: An employee born on March 15, 1990 would have the temporary password `Example.Org@03151990`.

7. Check **User must change password at next logon**.
8. Complete the wizard. Verify the new account appears in Active Directory.

   [[Newly created account visible in AD]]

---

### Step 3 — Update PER in the ERP System

1. Open the ERP system UI (`your-erp.example.com/UI/`) on your computer — must be on network or VPN
2. Navigate to **PER (Personnel Entry)**
3. Search for the new employee by name and open their record

   [[PER search results showing the new employee record]]

4. Locate the email address section of the record
5. Add a new email address entry:
   - **Email address:** the institutional address determined in Step 1 (e.g., `jsmith@example.org`)
   - **Type:** `INT` (Institution)
   - **Preferred:** mark as preferred

   [[PER record showing the new INT email address entry marked as preferred]]

6. Save the record

---

### Step 4 — Update REG in the ERP System

> ⚠️ See the [REG Troubleshooting Procedures](Troubleshooting%20Documents/REG%20Troubleshooting%20Procedures.md) document if the directory server does not update correctly after saving — this is a known issue.

1. From within the employee's record, navigate to **REG (Registry User Setup)**
2. Set the following fields:

   | Field | Value |
   |---|---|
   | Username | The portion of the email address before the `@` symbol (e.g., `jsmith`) |
   | User Domain | `LDAP` |
   | Env Operator Equivalent | `DMIUSER` |

   [[REG form with all three fields correctly filled in]]

3. Save the record

---

### Step 5 — Assign Hardware

New employees are typically assigned the hardware previously used by the employee in the same position. Hardware records are tracked in the Equipment Database on the IT Documents shared drive.

1. Open the Equipment Database:
   - Path: `/Volumes/Shared/IT Documents/Equipment Database.accdb`
   - Located in the `iswork` folder on the IT Documents shared drive
2. Locate the previous employee's hardware assignment for this position
3. Update the record to assign the equipment to the new employee
4. Note the assigned hardware (computer name, serial number, etc.) in the HR ticket for reference

[[Equipment Database showing a hardware assignment record being updated]]

---

### Step 6 — Update Phone Assignment

> ⚠️ Full documentation for this step is pending.

1. RDP to the Phonebook web server (server name TBD)
2. Locate the employee's record
3. Update the record with the office number provided by HR

> **Note:** Detailed phone assignment procedure will be documented in a future revision.

[[Placeholder — full phone assignment steps to be added]]

---

### Step 7 — Verify Login Access

Microsoft Entra syncs new Active Directory records approximately every **30 minutes**. After that window has passed:

1. Have the employee attempt to log in using their institutional credentials
2. Confirm successful login

If login fails after the 30-minute sync window, refer to the REG Troubleshooting Procedures document.

---

### Step 8 — Notify HR and the Employee

Once login is confirmed:

1. Reply to the original HR new hire ticket confirming IT setup is complete
2. Email the employee directly with their:
   - Institutional email address
   - Instructions for first login
   - Temporary password (if applicable) — share securely

[[Placeholder — add email template in future draft]]

---

## Notes

- **Hardware assignment** is tracked in the Equipment Database at `/Volumes/Shared/IT Documents/Equipment Database.accdb` (IT Documents shared drive). New employees typically receive the hardware previously assigned to the employee in that position.
- **Phone system setup** is partially documented — see Step 6. Full procedure details will be added in a future revision.
- **Username exceptions** are currently handled at the IT Director's discretion. A formal policy for preferred-name and duplicate-name scenarios may be worth discussing with leadership at some point, but no changes to the current approach are proposed here.
- The REG directory server issue is a known recurring problem. Always consult the [REG Troubleshooting Procedures](Troubleshooting%20Documents/REG%20Troubleshooting%20Procedures.md) document if the record does not behave as expected after saving.

---

## Responsibilities

| Role | Responsibility |
|---|---|
| HR | Creates all ERP system person, staff, and permissions records before submitting the new hire ticket |
| IT (this SOP) | Creates AD account, assigns AD groups, updates PER and REG, assigns hardware, updates phone record, notifies HR and employee |
| Employee | Tests login after Entra sync; reports any issues to IT |

---

## Revision History

| Version | Date | Author | Notes |
|---|---|---|---|
| 0.1 (Draft) | 20XX-01-15 | [Author] | Initial draft — covers AD creation and ERP system record updates only. Hardware and phone setup pending. |
| 0.2 (Draft) | 20XX-01-15 | [Author] | Added hardware assignment step (Equipment Database) and phone assignment stub; added Office Number to HR ticket reference; clarified access requirements apply to IT operator. |
