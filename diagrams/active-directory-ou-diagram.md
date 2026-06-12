# Active Directory OU Diagram

## Purpose

This diagram shows a sample Active Directory Organizational Unit structure for an IT support lab. It demonstrates how users, computers, groups, service accounts, admin accounts, and disabled accounts can be organized.

```mermaid
flowchart TD
    A["example.local Domain"]

    A --> B["OU=Users"]
    A --> C["OU=Computers"]
    A --> D["OU=Groups"]
    A --> E["OU=Service Accounts"]
    A --> F["OU=Admin Accounts"]
    A --> G["OU=Disabled Accounts"]

    B --> B1["OU=Administration"]
    B --> B2["OU=Finance"]
    B --> B3["OU=Human Resources"]
    B --> B4["OU=IT"]
    B --> B5["OU=Operations"]
    B --> B6["OU=Sales"]

    C --> C1["OU=Desktops"]
    C --> C2["OU=Laptops"]
    C --> C3["OU=Shared Workstations"]
    C --> C4["OU=Servers"]

    D --> D1["OU=Security Groups"]
    D --> D2["OU=Distribution Groups"]

    G --> G1["OU=Disabled Users"]
    G --> G2["OU=Disabled Computers"]
```

## What This Demonstrates

- Active Directory organization
- Department-based user structure
- Computer account separation
- Security group organization
- Disabled account management
- Basic Windows Server administration documentation

## Example Help Desk Use Cases

| Scenario | OU Area |
|---|---|
| New employee account | `OU=Users` under correct department |
| Company laptop | `OU=Computers/OU=Laptops` |
| Shared folder group | `OU=Groups/OU=Security Groups` |
| Departed employee | `OU=Disabled Accounts/OU=Disabled Users` |
| Service account | `OU=Service Accounts` |

## Notes

This is a sample lab diagram only. Real organizations may use different naming standards, OU designs, and security policies.
