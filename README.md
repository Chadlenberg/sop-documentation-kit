# SOP Documentation Kit

A starter kit for IT administrators to generate Standard Operating Procedures using [Claude Code](https://claude.ai/code). Describe a process conversationally, and Claude interviews you with structured questions, references your environment docs, and produces a polished SOP.

## How It Works

The workflow has four stages:

1. **Trigger** — You tell Claude you want to document a process
2. **Structured Interview** — Claude asks clarifying questions about triggers, prerequisites, steps, environments, security, and gotchas — one category at a time
3. **Reference Lookup** — Claude checks your server names and system acronyms to use correct terminology automatically
4. **Polished Output** — Claude generates a complete SOP following your template and saves it to `completed/`

**The self-building knowledge base:** The reference documents in `reference/` grow over time. When Claude encounters a system acronym it doesn't recognize, it asks you for the full name and adds it to the reference file. Each SOP session makes the next one faster and more consistent.

## Quick Start

1. Clone the repo:
   ```bash
   git clone https://github.com/Chadlenberg/sop-documentation-kit.git
   cd sop-documentation-kit
   ```

2. Customize `reference/server-names.md` — replace the example entries with your actual server names and common names your team uses

3. Customize `reference/form-acronyms.md` — replace with acronyms specific to your systems (or start empty and let Claude build it over time)

4. Open the folder in Claude Code:
   ```bash
   claude
   ```

5. Start documenting:
   > "I'd like to document the process of resetting a user's account password"

6. Answer Claude's clarifying questions — it will walk through each category one at a time

7. Find your completed SOP in `completed/`

## Customization Guide

### Server Names
Edit `reference/server-names.md` with two tables:
- **Server Name Mapping** — maps common names ("the database server") to actual hostnames (`SQLPROD-01`)
- **Actions That Imply Servers** — maps actions ("run a database query") to the server where that happens

Claude uses these to automatically translate casual references into precise documentation without asking you to clarify.

### System Acronyms
Edit `reference/form-acronyms.md` with acronyms your team uses. This file grows automatically — when you mention an acronym Claude hasn't seen, it asks for the full name and adds it.

### Template
Edit `templates/SOP-Template.md` to match your organization's SOP format. The default template includes: Objective, Prerequisites, Procedure, Notes, Responsibilities, Revision History, and Approval sections.

### CLAUDE.md
Edit `CLAUDE.md` to adjust:
- **Output location** — change `completed/` to wherever you want SOPs saved
- **Password vault name** — replace "your password manager" with your specific tool (e.g., "See 1Password for credentials")
- **Writing style** — adjust tone, step length, or formatting preferences
- **Question flow** — add or remove categories from the clarifying questions

## Examples

Three sanitized examples from production use are included in `examples/`:

| Example | Complexity | Demonstrates |
|---------|-----------|-------------|
| **Checking User Access to System Forms** | Simple | Single-system procedure, acronym expansion, report interpretation |
| **Creating a Service Account** | Medium | Multi-step across 5 systems, screenshot placeholders, error handling |
| **Onboarding a New Employee** | Complex | Cross-team handoffs (HR/IT/Employee), multiple system types, verification timing |

## Advanced: Screenshot Automation

For SOPs that involve web-based interfaces, you can automate screenshot capture during SOP creation using the [Playwright MCP server](https://github.com/microsoft/playwright-mcp). This allows Claude to navigate your systems, capture screenshots at each step, and embed them directly in the SOP.

This kit does not include screenshot automation, but it works well as an add-on. The `[[screenshot placeholder]]` syntax in generated SOPs marks exactly where screenshots should go.

## Project Structure

```
sop-documentation-kit/
├── CLAUDE.md               # Instructions that drive Claude's SOP generation
├── README.md               # This file
├── templates/
│   └── SOP-Template.md     # SOP document template
├── reference/
│   ├── server-names.md     # Server name mappings (customize for your env)
│   └── form-acronyms.md    # System acronym glossary (grows over time)
├── examples/               # Sanitized example SOPs
├── completed/              # Where generated SOPs are saved
└── work-in-progress/       # Drafts in progress
```

## License

MIT
