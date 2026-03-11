<!-- Sanitized example from production use. Replace system-specific details with your own. -->

# Creating a Service Account

## Objective

Create a new service account in the ERP system for use with payment processing vendors. This involves creating a person record, staff record, security operator, DMI registry entry, and service account registration.

## Prerequisites

- Access to the ERP system UI — requires your organization's network or VPN
  - **Production:** `your-erp.example.com/UI/`
  - **Test:** `your-erp-test.example.com/UI/`
- Security permissions to create records in PER (Personnel Entry), STF (Staff Records), SEC (Security Operator Definition), REG (Registry User Setup), and SVC (Service Account Setup)
- The service account name and purpose (e.g., vendor name like "PaymentVendor")

> This procedure can be performed in either production or test, depending on the needs of the stakeholder.

## Procedure

### 1. Create the Person Record (PER)

Open PER (Personnel Entry) in the ERP system UI and create a new person record.

- **Last Name:** `Service` (always "Service" for service accounts)
- **First Name:** The vendor or system name (e.g., `PaymentVendor`)

Save the record and note the ERP system ID number assigned — you will need this later.

### 2. Create the Staff Record (STF)

Open STF (Staff Records) and look up the person record you just created using the ERP system ID number.

The system will prompt "Record not on STAFF file. Create a STAFF record (Y/N)?" — click **Y**.

[[STF create staff record prompt dialog]]

Create a new Staff Record with the following values:

- **Staff Code:** A short identifier for the service account (e.g., `PVCash`)
- **Operator ID:** A login identifier (e.g., `PVCASHIER`)

When you submit the Operator ID value, the system will alert "Record not found -- Reenter or Add". Click **Add** to create the operator.

[[STF operator ID not found dialog with Add button]]

### 3. Set Up the Security Operator (SEC)

Clicking "Add" on the operator alert opens SEC (Security Operator Definition). Enter the following values:

- **Status:** `Active`
- **Opers Equivalent:** `No`
- **Name:** The operator name (e.g., `PVCashier`)

Click **Save**. You will be returned to the STF (Staff Records) screen.

[[SEC operator definition form with completed fields]]

### 4. Set Up the DMI Registry Entry (REG)

Back on the STF (Staff Records) screen, click the detail icon (paper icon) on the **DMI Registry Info** field. This opens REG (Registry User Setup). Enter the following values:

- **Person User ID:** The operator ID in lowercase (e.g., `pvcashier`)
- **User Domain:** `LDAP`
- **Env Operator Equivalent:** The operator ID (e.g., `PVCASHIER`)

Click **Save**. You will be returned to the STF (Staff Records) screen.

> Getting a "unable to communicate with the directory server" error? See [[REG Troubleshooting Procedures]].

[[REG registry user setup form with completed fields]]

### 5. Complete the Staff Record (STF)

Back on the STF (Staff Records) screen, set the remaining required fields:

- **Staff Type:** `S` (Staff)
- **Staff Status:** `C` (Current)

Click **Save**.

[[STF staff record with all fields completed]]

### 6. Register the Service Account (SVC)

Open SVC (Service Account Setup) and look up the person record. Set the following values:

- **Location:** `MAIN` (main campus)
- **Distribution:** `W101` (Web Payment)

All other fields can remain at their defaults. Click **Save**.

[[SVC service account setup form with completed fields]]

### 7. Send ID to Stakeholders

Provide the ERP system ID number (from Step 1) to the relevant stakeholders so they can configure their system to use the new service account for testing.

## Notes

- Service accounts always use "Service" as the last name by convention, with the vendor/system name as the first name
- The Operator ID, Person User ID, and Env Operator Equivalent should all reference the same identifier — just follow the casing conventions noted in each step
- The Distribution code `W101` is specifically for web-based payment processing

## Responsibilities

### Administrators
- IT DBA — creates the service account in the ERP system
- Stakeholders/vendors — test the service account in their system after receiving the ID

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | YYYY-MM-DD | [Author] | Initial SOP created during payment processing vendor service account setup |
| 1.1 | YYYY-MM-DD | [Author] | Added production screenshots, test/production environment note, corrected dialog wording |
