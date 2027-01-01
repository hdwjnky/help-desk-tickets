# User Locked Out of Domain Account

**Type:** Lab scenario (lockout triggered on purpose)

**Tools:** Active Directory Users and Computers, Event Viewer, Group Policy

**Environment:** Windows Server 2025 domain controller, Windows 11 domain client

## Overview

A user reported that his account was locked before a client call. I confirmed the lockout, traced it to his own computer, and unlocked the account without resetting his password. He was logged in again 10 minutes after the lockout.

> "It keeps saying my account is locked. I have a client call in 20 minutes. I swear I'm typing it right."

## Lab Environment

| Component | Details |
|---|---|
| Domain | kleinlogistics.local |
| Domain controller | DC01 (Windows Server 2025) |
| Client | CLIENT01 (Windows 11 Enterprise) |
| User | Ben Henry (bhenry), Sales |
| Lockout policy | 5 failed attempts, 15 minute lockout |

## 1. Reproducing the Issue

I entered the wrong password for the account several times. Windows first slowed down the sign-in attempts.

![Windows sign-in screen delaying the next attempt after invalid credentials](screenshots/sign-in-delay.png)

The account then locked. At this point, even the correct password does not work.

![Windows sign-in screen showing the account is locked out](screenshots/ben-locked-out.png)

## 2. Confirming the Lockout

I checked the account status in Active Directory before changing anything. A locked account and a forgotten password are different problems with different fixes.

![Active Directory showing the account lockout status as locked out](screenshots/lockout-status.png)

## 3. Finding the Source

I filtered the Security log on DC01 for Event ID 4740, which records account lockouts. It showed that the account locked at 9:01:01 AM and that the attempts came from CLIENT01.

![Event 4740 showing bhenry locked out from CLIENT01](screenshots/event-4740.png)

CLIENT01 is the user's own computer, which points to mistyped passwords. If the source had been a computer he does not use, I would have treated it as a possible attack and escalated it before unlocking the account.

## 4. Unlocking the Account

I unlocked the account from the Account tab. I did not reset the password because the user still knew it, and a reset would have slowed him down before his call.

![Account tab in Active Directory with Unlock account selected](screenshots/unlock-account.png)

## 5. Verifying the Fix

Event ID 4767 confirmed that the account was unlocked at 9:08:23 AM.

![Event 4767 showing the account was unlocked](screenshots/event-4767-unlock.png)

The user then signed in with his existing password.

![Command Prompt showing bhenry signed in to the domain](screenshots/ben-logged-in.png)

## Response to the User

> Hi Ben, your account is unlocked and your password is the same as before. It locked because the wrong password was entered too many times on your computer. If that wasn't you, let me know right away. Good luck on your call.

## Key Takeaways

- Checking the lockout status first avoids an unnecessary password reset.
- Event ID 4740 shows which computer caused the lockout, which helps separate a typo from an attack.
- Repeated lockouts often come from an old password saved on another device.
- I used the domain Administrator account in this lab. In production, I would use a delegated help desk account that can only unlock accounts and reset passwords.

## Skills Demonstrated

Active Directory · Account Lockout · Event Viewer · Windows Security Logs · Troubleshooting · User Communication · Documentation

## Disclaimer

This is a home lab with a fictional company and users. I triggered the lockout on purpose for practice.
