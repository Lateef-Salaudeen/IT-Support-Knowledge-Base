# How I Reset a Forgotten Windows Password

## Problem

A user cannot sign in because they forgot their password, or the account is locked.

## First, I confirm who I am helping

Before I reset anything, I confirm the person is the real owner of the account. I follow the company's identity check. I never send a password by chat or plain email.

## My steps

First I find out which type of account it is.

### 1. Microsoft account (an email address)

1. On the sign-in screen I choose "I forgot my password", or the user goes to the Microsoft account recovery page on another device.
2. They verify with the code sent to their backup email or phone.
3. They set a new password and sign in.

### 2. Local account (a name only)

1. On the sign-in screen I choose "Reset password" and answer the security questions.
2. If no questions were set, I sign in with another administrator account.
3. I open Command Prompt as administrator and run:
   ```
   net user <username> <new password>
   ```
   On Windows Pro I can also use `lusrmgr.msc` > Users > right-click the user > Set Password.
4. I tell the user that a reset done by an administrator can lose access to files encrypted with the old password and to saved credentials.

### 3. Work account (Active Directory)

1. I open Active Directory Users and Computers and find the user.
2. I right-click the user > Reset Password, and tick "User must change password at next logon".
3. If the account is locked, I tick "Unlock the user's account".
4. I can also do it in PowerShell:
   ```
   Set-ADAccountPassword -Identity <username> -Reset -NewPassword (Read-Host -AsSecureString "New password")
   Unlock-ADAccount -Identity <username>
   ```

## After the reset

- I use a temporary password and make the user change it at the first sign-in.
- I check that email, Wi-Fi and other apps accept the new password.
- I write the ticket note: who, when, how the identity was checked.

## When to escalate

- I cannot confirm the person's identity.
- The drive is encrypted with BitLocker and asks for a recovery key.
- The account keeps locking itself (an old saved password on another device is a common cause).

## How I help prevent it

- Set up multi-factor authentication.
- Use a password manager.
- Turn on self-service password reset where the system allows it.
