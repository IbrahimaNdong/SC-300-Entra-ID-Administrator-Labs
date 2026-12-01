# Lab 04 – Configure External Collaboration Settings

**Skills:** External identities · Guest access control · B2B collaboration · Least privilege  
**Tools:** Microsoft Entra admin center  
**Based on:** [Microsoft SC-300 Lab 04](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_04_ConfigureExternalCollaborationSettings.html) (write-up, screenshots, and notes are my own)

> **Result:** I set the tenant up for approved guest access. Guests can sign up through user flows and sign in with a one-time passcode, they can see only their own profile, and only members and users in admin roles can invite them.

---

## Objective
Configure the tenant-wide settings that control how external guests are invited, how they sign in, and what they can see in the directory.

## Why it matters
Guests are people outside the organization, so they should get the least access that lets them do their work. These settings decide who can bring guests in and how much of the directory a guest can see, which limits exposure if a guest account is compromised.

## What I built
- Guest self-service sign-up through user flows turned on
- Email one-time passcode enabled as a sign-in method for guests
- Guest user access set to the most restrictive level
- Guest invitations limited to members and users in admin roles
- Collaboration restrictions reviewed and left at the defaults

---

## Evidence

| # | Action | Screenshots |
|---|--------|------------|
| 1 | Guest self-service sign-up set to Yes | <img src="./Screenshots/01-self-service-signup-yes.png" alt="Enable guest self-service sign up via user flows set to Yes" width="300"/> |
| 2 | Email one-time passcode enabled | <img src="./Screenshots/02-email-otp-enabled.png" alt="Email one-time passcode identity provider set to enabled" width="300"/> |
| 3 | Guest user access set to most restrictive | <img src="./Screenshots/03-guest-access-restricted.png" alt="Guest user access restricted to their own directory objects" width="300"/> |
| 4 | Guest invite settings | <img src="./Screenshots/04-guest-invite-settings.png" alt="Guest invite settings limited to members and admin roles" width="300"/> |
| 5 | Collaboration restrictions reviewed | <img src="./Screenshots/05-collaboration-restrictions.png" alt="Collaboration restrictions left at the default settings" width="300"/> |

---

## Step-by-step

### 1. Enable guest self-service sign-up
In the Entra admin center, went to **Entra ID → Users → All users → User settings → Manage external user collaboration settings**, set **Enable guest self-service sign up via user flows** to **Yes**, and saved.

### 2. Enable email one-time passcode
Opened **Entra ID → External Identities → All identity providers**, selected **Email one-time passcode**, chose **Configured**, made sure **Yes** was selected, and saved.

### 3. Restrict guest user access
In **External Identities → External collaboration settings**, under **Guest user access**, selected the most restrictive option: guests can see only the properties and memberships of their own directory objects.

### 4. Limit who can invite guests
Under **Guest invite settings**, selected the option that lets member users and users in specific admin roles invite guests, and kept guests from inviting other guests.

### 5. Review collaboration restrictions
Looked at the allow and deny list options under **Collaboration restrictions** and kept the default settings. Then saved.

---

## Troubleshooting
- **Self-service sign-up setting hard to find:** it isn't on the External Identities page I opened first. The route that worked was **Users → All users → User settings → Manage external user collaboration settings**.

## What I learned
- Guest access has three levels, from the same access as members to access limited to their own profile. The most restrictive is the best fit for least privilege.
- Guest invitations can be limited to members, to users in specific admin roles, or turned off for everyone.
- A tenant can have an allow list or a deny list of domains, but not both.
- Domain lists don't affect guests who have already redeemed an invitation.

## Cleanup
Left the settings in place for the remaining labs, including adding guest users in Lab 05.
