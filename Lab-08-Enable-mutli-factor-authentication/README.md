# Lab 08 – Enable Multifactor Authentication

**Skills:** Multifactor authentication · Conditional Access · Per-user MFA · Authentication methods  
**Tools:** Microsoft Entra admin center · Office portal  
**Based on:** [Microsoft SC-300 Lab 08](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_08_EnableAzureADMultiFactorAuthentication.html) (write-up, screenshots, and notes are my own)

> **Result:** I required MFA for a test user with a Conditional Access policy, and that user was prompted to register for MFA when signing in to Office. I also enabled per-user MFA for a second user and confirmed its status changed to Enabled.

---

## Objective
Review the MFA options in Microsoft Entra ID, require MFA for a user through a Conditional Access policy, and compare that with the older per-user MFA setting.

## Why it matters
A password alone is easy to steal or guess. Requiring a second verification step protects an account even when its password is compromised, and Conditional Access lets an admin decide exactly who is asked for it and when.

## What I built
- A review of the cloud-based MFA service settings and supported verification methods
- A Conditional Access policy that requires MFA for one user when they access Office 365
- A sign-in test showing the MFA registration prompt
- Per-user MFA enabled for a second user

---

## Evidence

| # | Action | Screenshots |
|---|--------|------------|
| 1 | MFA service settings reviewed | <img src="./Screenshots/01-mfa-service-settings.png" alt="Additional cloud-based multifactor authentication settings page" width="300"/> |
| 2 | Conditional Access policy requiring MFA | <img src="./Screenshots/02-ca-policy.png" alt="Conditional Access policy requiring multifactor authentication for one user and Office 365" width="300"/> |
| 3 | MFA setup prompt at sign-in | <img src="./Screenshots/03-mfa-setup-prompt.png" alt="More information required prompt to set up multifactor authentication" width="300"/> |
| 4 | Per-user MFA status shows Enabled | <img src="./Screenshots/04-per-user-mfa-enabled.png" alt="User list showing the per-user MFA status as Enabled" width="300"/> |

---

## Step-by-step

### 1. Review the MFA options
In the Entra admin center, searched for **Multifactor authentication**, and under **Configure** opened **Additional cloud-based multifactor authentication settings**. Reviewed the verification methods that were selected and the app passwords option.

### 2. Create a Conditional Access policy for MFA
Went to **Entra ID → Conditional Access → New policy** and named it for the test user. Under **Users**, selected the test user. Under **Target resources**, selected **Office 365**. Under **Network**, included any network or location. Under **Grant**, selected **Require multifactor authentication**, set **Enable policy** to **On**, and created it.

### 3. Test the sign-in
In a private browser window, signed in to office.com as the test user. Instead of going straight in, the sign-in asked me to set up the Authenticator app and register for MFA.

### 4. Enable per-user MFA
In **Entra ID → Users → All users**, selected **Per-user MFA**, chose a second test user, and selected **Enable MFA**. Confirmed in the list that the status showed **Enabled**.

---

## Troubleshooting
- **Sign-in failure screen:** the Office sign-in showed an error with several options at first, and selecting **Try Again** continued to the MFA prompt.

## What I learned
- Conditional Access can require MFA for chosen users, apps, and locations, which makes it the more flexible approach.
- Per-user MFA is the older method and applies to all of a user's sign-ins, so it is less targeted.
- A new MFA requirement makes users register a verification method the first time they sign in.

## Cleanup
Left the Conditional Access policy and the per-user MFA setting in place.
