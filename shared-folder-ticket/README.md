# User Denied Access to Shared Folder

**Type:** Lab scenario (simulated access request)

**Tools:** Active Directory Users and Computers, Command Prompt, File Explorer

**Environment:** Windows Server 2025 domain controller, Windows 11 domain client

## Overview

An HR employee needed temporary access to the Sales shared folder. I gave her access through the Sales security group instead of changing the folder's permissions. She was still denied after the change, and I traced that to her login using an old list of groups.

> "I'm helping Sales with hiring this month and need to get to their files. It says I don't have permission. Ben said it's fine."

## Lab Environment

| Component | Details |
|---|---|
| Domain | kleinlogistics.local |
| File server | DC01 (Windows Server 2025) |
| Client | CLIENT01 (Windows 11 Enterprise) |
| User | Maria Berret (mberret), HR |
| Folders | `\\DC01\HR`, `\\DC01\Sales` |

## 1. Confirming the Problem

The user could open her own department's folder, so her account and network connection were working.

![Maria Berret accessing the HR shared folder](screenshots/maria-hr-file.png)

The Sales folder returned a permission error. This means she reached the folder but was not allowed in.

![Permission error when Maria opens the Sales folder](screenshots/maria-sales-denied.png)

The access rules worked the same way for Sales. Ben could open the Sales folder but not HR.

![Ben Henry accessing the Sales shared folder](screenshots/ben-sales-file.png)

![Permission error when Ben opens the HR folder](screenshots/ben-hr-denied.png)

## 2. Getting Approval

A coworker saying it is fine is not enough to grant access. The request needs approval from the person responsible for the folder, which is the Sales manager. I simulated that approval for this lab and recorded an end date of January 31, 2027.

## 3. Granting Access

Only members of Sales-Staff can open the Sales folder, and Maria was not a member.

![Sales-Staff group with only Ben Henry as a member](screenshots/sales-staff-before.png)

I added her to the group. Using groups keeps access in one place and makes it easy to remove later.

![Sales-Staff group with Ben Henry and Maria Berret as members](screenshots/sales-staff-after.png)

## 4. Troubleshooting the Remaining Error

Maria was still denied after the change.

![Maria still denied access to the Sales folder after being added to the group](screenshots/maria-still-denied.png)

Windows builds a user's group list at sign-in, so her session did not include the new group. After she signed out and back in, the folder opened.

Her session still listed only HR-Staff, even though Active Directory showed both groups. Windows most likely signed her in with cached information. I restarted CLIENT01, and both groups appeared.

```powershell
whoami /groups | findstr Staff
```

![Command output showing HR-Staff and Sales-Staff](screenshots/maria-groups-after.png)

## 5. Verifying the Fix

Maria opened the Sales folder and saved a file, which confirmed that she could read and edit its contents.

![Maria accessing the Sales folder with a file she created](screenshots/maria-sales-open.png)

## Key Takeaways

- Access should be approved by the folder's owner, not by a coworker.
- Adding users to groups is easier to manage than editing folder permissions.
- Group changes do not apply until the user signs in again. If the groups still look wrong, a restart is the next step.
- Temporary access needs an end date, or users slowly collect access they no longer need.

## Skills Demonstrated

Active Directory · Security Groups · NTFS and Share Permissions · Least Privilege · Troubleshooting · Documentation

## Disclaimer

This is a home lab with a fictional company and users. The request and approval were simulated. Shared folders are on the domain controller only because this is a small lab.
