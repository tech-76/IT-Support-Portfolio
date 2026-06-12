# Active Directory OU Structure Diagram

## Purpose

This diagram shows a professional sample Active Directory Organizational Unit structure for an IT support lab. It demonstrates how a Windows domain can organize users, computers, groups, administrative accounts, service accounts, and disabled objects in a clear and support-friendly structure.

```mermaid
flowchart LR
    A["example.local<br/>Active Directory Domain"]

    A --> U["OU=Users"]
    A --> C["OU=Computers"]
    A --> G["OU=Groups"]
    A --> S["OU=Service Accounts"]
    A --> ADM["OU=Admin Accounts"]
    A --> D["OU=Disabled Objects"]

    U --> U1["OU=Administration<br/>Admin staff user accounts"]
    U --> U2["OU=Finance<br/>Finance department users"]
    U --> U3["OU=Human Resources<br/>HR department users"]
    U --> U4["OU=IT<br/>IT support and technical users"]
    U --> U5["OU=Operations<br/>Operations users"]
    U --> U6["OU=Sales<br/>Sales and customer-facing users"]

    C --> C1["OU=Desktops<br/>Office desktop computers"]
    C --> C2["OU=Laptops<br/>Assigned mobile devices"]
    C --> C3["OU=Shared Workstations<br/>Front desk / shared PCs"]
    C --> C4["OU=Servers<br/>Domain and application servers"]
    C --> C5["OU=Test Devices<br/>Lab and testing machines"]

    G --> G1["OU=Security Groups<br/>Access control groups"]
    G --> G2["OU=Distribution Groups<br/>Email distribution lists"]
    G --> G3["OU=Application Groups<br/>Software and app access"]
    G --> G4["OU=VPN Groups<br/>Remote access groups"]

    S --> S1["svc-backup<br/>Backup service account"]
    S --> S2["svc-print<br/>Print service account"]
    S --> S3["svc-monitoring<br/>Monitoring service account"]

    ADM --> ADM1["admin-j.smith<br/>Privileged admin account"]
    ADM --> ADM2["helpdesk-admins<br/>Delegated support admins"]
    ADM --> ADM3["domain-admins<br/>Restricted admin group"]

    D --> D1["OU=Disabled Users<br/>Former employee accounts"]
    D --> D2["OU=Disabled Computers<br/>Retired computer objects"]
    D --> D3["OU=Quarantine<br/>Objects pending review"]

    classDef domain fill:#1f2937,stroke:#111827,color:#ffffff,stroke-width:2px;
    classDef primary fill:#dbeafe,stroke:#2563eb,color:#111827,stroke-width:1px;
    classDef users fill:#ecfdf5,stroke:#059669,color:#111827,stroke-width:1px;
    classDef computers fill:#fef3c7,stroke:#d97706,color:#111827,stroke-width:1px;
    classDef groups fill:#ede9fe,stroke:#7c3aed,color:#111827,stroke-width:1px;
    classDef service fill:#fce7f3,stroke:#db2777,color:#111827,stroke-width:1px;
    classDef disabled fill:#fee2e2,stroke:#dc2626,color:#111827,stroke-width:1px;

    class A domain;
    class U,C,G,S,ADM,D primary;
    class U1,U2,U3,U4,U5,U6 users;
    class C1,C2,C3,C4,C5 computers;
    class G1,G2,G3,G4 groups;
    class S1,S2,S3,ADM1,ADM2,ADM3 service;
    class D1,D2,D3 disabled;
```

## What This Diagram Demonstrates

* Active Directory domain organization
* Department-based user account structure
* Computer account separation by device type
* Security group and distribution group organization
* Service account separation
* Administrative account separation
* Disabled user and computer account management
* Basic Windows Server and Active Directory documentation

## Why This Structure Is Useful

A clean OU structure helps IT support teams manage user accounts, computer accounts, permissions, and troubleshooting workflows more efficiently. It also supports better onboarding, offboarding, group policy planning, and access control.

## Example Help Desk Use Cases

| Scenario                   | Recommended OU Area                         |
| -------------------------- | ------------------------------------------- |
| New employee account       | `OU=Users` under the correct department     |
| New laptop deployment      | `OU=Computers/OU=Laptops`                   |
| Shared front desk computer | `OU=Computers/OU=Shared Workstations`       |
| Shared folder access group | `OU=Groups/OU=Security Groups`              |
| VPN access request         | `OU=Groups/OU=VPN Groups`                   |
| Application access request | `OU=Groups/OU=Application Groups`           |
| Departed employee account  | `OU=Disabled Objects/OU=Disabled Users`     |
| Retired computer object    | `OU=Disabled Objects/OU=Disabled Computers` |
| Backup service account     | `OU=Service Accounts`                       |
| Help desk admin account    | `OU=Admin Accounts`                         |

## Support Notes

* User accounts should be placed in the correct department OU.
* Computer accounts should be separated from user accounts.
* Security groups should be used for access management instead of assigning permissions directly to individual users.
* Service accounts should be separated from normal user accounts.
* Admin accounts should be separate from standard user accounts.
* Disabled accounts should be moved to a disabled or quarantine OU according to company policy.
* All account changes should be documented in a ticket.

## Disclaimer

This is a sample lab diagram for portfolio and learning purposes. Real organizations may use different OU naming standards, security models, Group Policy designs, and administrative procedures.
