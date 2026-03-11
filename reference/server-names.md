# Server Names Reference

This document maps common server names to actual hostnames. Claude uses this to automatically translate casual references into precise documentation.

**How to customize:** Replace the example entries below with your organization's actual server names. Add new entries as you document more procedures.

## Server Name Mapping

| Common Name | Actual Server Name | IP Address (optional) |
|---|---|---|
| Production Database Server | YOURDB-PROD | |
| Test Database Server | YOURDB-TEST | |
| Production App Server | YOURAPP-PROD | |
| Web Server | YOURWEB-01 | |
| Active Directory Server | YOURDC-01 | |
| File Server | YOURFS-01 | |

## Actions That Imply Servers

When a user describes an action, use this table to determine which server is involved. Look up the server's actual name from the table above.

| Action | Server Required |
|---|---|
| Access the admin console | Production App Server |
| Open Active Directory Users and Computers | Active Directory Server |
| Check the web application logs | Web Server |
| Run a database query | Production Database Server |

**Important:** Do NOT ask the user which server they used if the action or common name appears in these tables. Automatically translate and document with the proper server name.
