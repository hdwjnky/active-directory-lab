# Active Directory Lab: Building and Testing Least Privilege

**Type:** Home lab

**Tools:** Active Directory Users and Computers, Group Policy, PowerShell, VMware Workstation Pro

**Environment:** Windows Server 2025 domain controller, Windows 11 Enterprise client

## Overview

I built a small Active Directory domain for a fictional company, Klein Logistics, and set up password, lockout, workstation, and folder access policies. I also delegated password resets to the IT team so they did not need full admin rights. When I tested the delegation, the help desk account could still reset the CEO's password. I traced this to an extra group membership, removed it, and confirmed the limit worked.

## Lab Environment

| Component | Details |
|---|---|
| Domain | kleinlogistics.local |
| Domain controller | DC01, Windows Server 2025 (192.168.118.10) |
| Client | CLIENT01, Windows 11 Enterprise |
| Network | VMware NAT |
| Departments | Executives, IT, Sales, HR, Warehouse |

```mermaid
graph LR
    A[CLIENT01<br/>Windows 11] -->|Logins, DNS, policies| B[DC01<br/>Domain Controller]
    B --> C[Group Policy]
    B --> D[HR share]
    B --> E[Sales share]
```

## 1. Building the Domain

I gave DC01 a static IP address because clients depend on it for DNS and logins.

![Static IPv4 settings on DC01](screenshots/dc01-static-ip.png)

I created an organizational unit for each department and one for workstations. Each employee belongs to a department security group. The IT employee has a standard account for daily work and a separate admin account.

![Active Directory organizational units with CLIENT01 in Workstations](screenshots/ou-structure.png)

## 2. Strengthening Account Policies

The default minimum password length was 7 characters.

![Account policy output showing a minimum password length of 7](screenshots/pass-policy-before.png)

I raised it to 14 characters.

![Account policy output showing a minimum password length of 14](screenshots/pass-policy-after.png)

I also set accounts to lock for 15 minutes after 5 failed attempts. This slows down password guessing without locking users out permanently.

![Group Policy lockout settings with a threshold of 5 and a 15 minute duration](screenshots/lockout-policy.png)

## 3. Restricting Shared Folders

I created shared folders for HR and Sales. The share allows signed-in domain users to connect, and NTFS permissions control who can open the folder.

![HR folder shared on the network](screenshots/hr-share.png)

I removed inherited permissions from each folder because new folders on the C: drive allow all domain users to read them by default. Only the department's group, administrators, and the system have access.

![HR folder permissions after inheritance was removed](screenshots/hr-ntfs-permissions.png)

I switched the HR folder to the HR-Staff group after removing duplicate groups. I tested access from both departments in my [shared folder ticket](https://github.com/hdwjnky/help-desk-tickets/tree/main/shared-folder-ticket).

## 4. Applying a Workstation Policy

I created a Group Policy for workstations that locks the screen after 15 minutes of inactivity and shows a notice before sign-in.

![Workstation policy with the inactivity limit and sign-in message](screenshots/workstation-policy.png)

CLIENT01 received the policy after a restart.

![Sign-in notice displayed on CLIENT01](screenshots/login-banner.png)

## 5. Delegating Password Resets

I gave the IT-Admins group permission to reset passwords and unlock accounts for Sales, HR, and Warehouse. I left out Executives and IT so a stolen help desk account could not be used to take over those accounts.

![Delegated permissions on the Sales OU and none on the Executives OU](screenshots/least-priv-itadmin.png)

## 6. Testing the Delegation

I used the IT admin account to reset two passwords. The Sales reset should work, and the CEO reset should fail. Both worked.

![Both password resets succeeding with the IT admin account](screenshots/delegation-test-before.png)

## 7. Finding and Fixing the Cause

I checked the account's group memberships and found that it was also in Domain Admins. Permissions from every group add up, so Domain Admins overrode the limits I had set.

![Group membership showing the IT admin account in Domain Admins](screenshots/jsmith-adm-groups-before.png)

I confirmed that the built-in Administrator account was still in Domain Admins, then removed the IT admin account.

```powershell
Remove-ADGroupMember "Domain Admins" -Members jsmith-adm
```

![Group membership after removal from Domain Admins](screenshots/jsmith-adm-groups-after.png)

## 8. Verifying the Fix

I ran the same test again. The Sales reset worked, and the CEO reset was denied.

![The Sales password reset succeeding and the CEO reset being denied](screenshots/delegation-test-after.png)

## Key Takeaways

- Setting a permission is not the same as confirming it works. The problem only appeared when I tested it.
- Group permissions add up, so one powerful group can cancel out careful limits.
- Domain Admins should have as few members as possible.
- Separate admin accounts reduce the damage if a daily account is compromised.
- In production, shared folders belong on a separate file server, not a domain controller.

## Next Steps

- Collect and review domain controller logs
- Test the domain's defenses and write detections for what I find

## Skills Demonstrated

Active Directory · Group Policy · Least Privilege · Delegation · NTFS and Share Permissions · PowerShell · Windows Server 2025 · Documentation

## Disclaimer

This is an isolated home lab with a fictional company and users. All accounts and data were created for practice.
