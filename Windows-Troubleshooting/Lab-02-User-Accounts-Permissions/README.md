
# Lab 02: Windows User Accounts & Permissions

## 1. Overview

**Category:** Windows Support  
**Level:** Beginner  
**Environment:** Windows 11  
**Tools:** Windows Settings, netplwiz, User Account Control (UAC)

### Objective

Understand Windows user account types, administrator privileges, User Account Control (UAC), and how permissions affect software installation.

## 2. Concepts Covered

### Standard User
A standard user has limited permissions and can perform everyday tasks without unrestricted access to system-level settings.

### Administrator
An administrator can perform system management tasks, install software, manage accounts, and modify protected settings.

### User Account Control (UAC)
UAC is a Windows security feature that requests approval or administrator credentials when an action requires elevated permissions.

### Principle of Least Privilege
Users should receive only the permissions necessary to perform their responsibilities.

## 3. Practical Investigation

### Step 1 — Inspect Windows Accounts

Opened the Windows Run dialog using:

`Windows + R`

Executed:

`netplwiz`

Inspected the account and group information displayed.

### Step 2 — Check Account Type

Navigated to:

Settings → Accounts → Your info

**Observed result:** My current Windows account is an Administrator.

No account permissions or system settings were changed.

## 4. Simulated Help Desk Scenario

**Ticket #1045 — Software Installation Permission Issue**

**User report:**

A standard user attempts to install an application, but Windows requests administrator credentials.

### Investigation and Recommended Actions

1. Verify which application the user wants to install.
2. Confirm whether the software is approved by the organization.
3. Check the user's authorization.
4. Request an authorized administrator to perform the installation if required.
5. Document the investigation and outcome.

## 5. Security Considerations

- Never share administrator credentials.
- Do not disable UAC to bypass permission restrictions.
- Verify software sources and organizational approval.
- Follow organizational access-control policies.
- Apply the Principle of Least Privilege.

## 6. What I Learned

- The difference between Standard User and Administrator accounts.
- How to inspect Windows account configuration.
- The purpose of UAC.
- Why administrator privileges should be controlled.
- How an L1 technician should handle software installation permission requests.

## 7. Conclusion

This lab provided practical exposure to Windows account configuration and introduced important access-control and security principles relevant to entry-level IT Support.

The practical account inspection was performed on my own Windows laptop. The software installation incident was a simulated support scenario.
