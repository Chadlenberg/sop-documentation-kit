<!-- Sanitized example from production use. Replace system-specific details with your own. -->
---
Platform: ERP System
---
#SOP
# Objective
Verify whether a user has access to a specific ERP system form and identify which security classes grant or deny that access.

# Procedure

## 1. Access the SSR Form
1. Open the ERP system UI (your-erp.example.com/UI/) on your computer
   - **Requirement:** Must be on your organization's network or connected to VPN
2. Navigate to SSR (Security Summary Report)

[[ERP UI home screen with SSR form search]]

## 2. Enter the Form to Check
1. In the **Process** field at the top of the form, enter the form acronym you want to check
   - Example: `PER` (Personnel Entry), `STTR`, `STU`, etc.

[[SSR form with Process field showing PER form acronym entered]]

## 3. Select Report Scope
In the **Show user rights for** dropdown, select one of the following options based on your needs:

[[SSR form showing Show User Rights For dropdown with all options visible]]

| Option | When to Use | Description |
|--------|-------------|-------------|
| **Selected Users** | User-specific troubleshooting (most common) | Returns access details only for specified users |
| **ACCESS** | View all users with access | Returns list of all ERP system users who have access to the form |
| **ALL** | Complete system audit | Runs report for all users in the system |
| **NONE** | Security class analysis only | Returns only security class influence data without user-specific access details |

## 4. Specify Users (If Using "Selected Users")
If you selected **Selected Users** in Step 3:
1. Navigate to the **User limit list** section below the dropdown
2. Enter ERP system usernames, **one per line**
3. Add all users you need to check

[[SSR form showing User Limit List with usernames entered]]

## 5. Generate the Report
1. Save out of the form
2. Select your preferred report output format (standard organizational process)

## 6. Interpret the Report

### Section 1: Security Class Influence
The first section shows which security classes affect access to this form:

[[SSR report Section 1 showing Security Class Influence table]]

```
Appln  Class                Usage
------ -------------------- ------------------------------------------------------------------------
ST     REGISTRAR_WORK_STUDY Privileged
```

- **Appln:** Application code (e.g., ST = Student)
- **Class:** Security class name
- **Usage:** Access level granted by this class (Privileged, Read-Only, etc.)

### Section 2: Process Access Points
Lists background processes the form touches. Used for debugging in other scenarios.

### Section 3: User Access Rights
Lists each user with one of the following access levels:
- **Full Access:** User can view and modify data
- **Read Only Access:** User can view but not modify data
- **No Access:** User cannot access the form

[[SSR report Section 3 showing User Access Rights]]

## 7. Next Steps Based on Results

**If user lacks required access:**
- Proceed to SCD (Security Class Definition) form to add user to appropriate security class
- If no existing security class provides the needed access level (e.g., Read Only needed but only Full Access classes exist), create a new security class using SCD (Security Class Definition) form
- > **Warning:** Adding/modifying security classes is a separate procedure

# Notes

## Prerequisites
- **Access Level Required:** IT Administrator privileges in the ERP system
- **Network:** Your organization's network or VPN connection required

## Common Use Cases
- User reports inability to access a required form
- Proactive permission audits
- Establishing new role with undocumented permission requirements

## Report Scope Recommendations
- **Troubleshooting individual user issues:** Use "Selected Users"
- **Auditing who has access to sensitive forms:** Use "ACCESS"
- **Complete security review:** Use "ALL" (generates large report)
- **Analyzing security class structure only:** Use "NONE"

## Understanding Security Class Assignment
The ERP system uses additive security classes. Users inherit permissions from all security classes assigned to them in SCD. If any assigned class grants access, the user has access—even if another class would deny it.

# Responsibilities

## IT Administrators
- Run SSR reports to verify user access
- Interpret report results to identify missing or incorrect permissions
- Document findings when investigating access issues
- Follow up with security class modifications via SCD as needed

## Users
- Report form access issues to IT with specific form acronym
- Provide justification for why access is needed (for security audit trail)

# Revision History
- **Version 1.0:** Initial SOP created on YYYY-MM-DD

#### Approval
- **Approved By:** [Insert Person]
- **Date:** [Approval Date]
