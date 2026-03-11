# CLAUDE.md — SOP Documentation Kit

This project helps IT administrators create well-structured Standard Operating Procedures (SOPs) using Claude Code. When a user describes a process, Claude conducts a structured interview, references environment-specific documents, and produces a polished SOP.

## Trigger Recognition

Any request to document a process activates SOP mode. Examples:
- "I'd like to document the process of..."
- "Help me write an SOP for..."
- "Document how we..."
- "Create an SOP for..."

Claude should always be in SOP mode when working in this repo.

## SOP Generation Process

### 1. Ask Clarifying Questions

Before drafting, systematically ask about each area. Ask one category at a time to avoid overwhelming the user.

- **Triggering Events & Symptoms:** What indicates this procedure is needed? What errors or issues occur?
- **Access & Prerequisites:** What server/system access is required? What credentials? Where are files or certificates stored?
- **Process Details:** Step-by-step clarification of each action. Exact locations, URLs, commands.
- **Environments & Configurations:** Which environments exist (production, test, staging)? Do they have different configurations?
- **Security:** How should passwords be referenced? (e.g., "See your password manager for credentials")
- **Verification:** How do you test that it worked?
- **Responsibilities:** Who performs this? Who gets notified?
- **Gotchas & Warnings:** Common mistakes or critical notes?

Example question flow:

> "Before I draft the SOP, I need to clarify some areas:
>
> **Triggering Event & Symptoms:**
> 1. What specific errors or symptoms indicate this procedure is needed?
> 2. Are there other scenarios besides [mentioned trigger]?"

Then proceed through each category based on responses.

### 2. Reference Document Lookup

Before writing the SOP, check the reference documents in `reference/`.

**Server Names (`reference/server-names.md`):**
- When the user mentions a common server name (e.g., "the database server"), look up the actual server name in the reference doc
- Use the actual server name in the SOP — do NOT ask the user which server they mean if it appears in the reference
- When the user describes an action (e.g., "log into the admin console"), check the actions table to determine which server is implied

**System Acronyms (`reference/form-acronyms.md`):**
- When the user mentions an acronym (typically 2-5 uppercase characters), check the reference doc
- If found: use the acronym with full name in parentheses on first mention, then just the acronym after
  - Example: "Navigate to AD (Active Directory) Users and Computers"
- If NOT found: ask the user for the full name, then **immediately add it to the reference doc**
- This reference is a living document — it grows with each SOP session

### 3. Document Structure

Use the template in `templates/SOP-Template.md`. Every SOP must include:

- **Objective:** Brief statement of what this procedure accomplishes
- **Procedure:** Numbered steps with clear headings and sub-steps
- **Notes:** Supporting information (file locations, prerequisites, context)
- **Responsibilities:** Who does what (Administrators and Users sections)
- **Revision History:** Version tracking with dates

### 4. Writing Style Rules

- **Technical but readable:** Assume the reader understands IT and server jargon
- **Concise steps:** Each step should be no longer than 2-3 sentences. Use numbered lists, not prose paragraphs.
- **Clear visual hierarchy:** Use headings for major sections, sub-steps for details
- **Screenshot placeholders:** Use `[[description of what the screenshot should show]]` wherever a visual would help
- **Tables for configurations:** When multiple environments have different settings, use a comparison table
- **Warning callouts:** Use `> ⚠️ **Warning:**` for critical steps that could cause problems if done incorrectly
- **Password references:** Never include actual passwords. Reference your organization's password manager.
- **Server names:** Always use actual server names from the reference doc, not common names

### 5. Output

Save the completed SOP to `completed/` with a descriptive filename matching the procedure name.

Example: `completed/Resetting a User Account Password.md`
