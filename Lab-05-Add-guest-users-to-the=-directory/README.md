# Lab 05 – Add Guest Users to the Directory

**Skills:** External identities · B2B collaboration · Guest invitations · Bulk operations · Microsoft Graph PowerShell  
**Tools:** Microsoft Entra admin center · Microsoft Graph PowerShell  
**Based on:** [Microsoft SC-300 Lab 05](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_05_AddGuestUsersToTheDirectory.html) (write-up, screenshots, and notes are my own)

> **Result:** I invited external users to the tenant three ways: one at a time in the portal, in bulk from a CSV file, and with Microsoft Graph PowerShell. Each one appeared in the directory with the user type Guest.

---

## Objective
Invite people from outside the organization as guest users, and learn how to do it individually and at scale.

## Why it matters
Companies work with vendors and partners who need access to some resources. Guest accounts let those people sign in with their own credentials instead of getting full internal accounts. Bulk and scripted invitations make it practical to onboard a whole partner team at once.

## What I built
- A guest user invited through the Entra admin center
- Multiple guests invited from a CSV file with the bulk invite tool
- A guest invited with the `New-MgInvitation` command in Microsoft Graph PowerShell
- A check in All users that each invited account has the user type Guest

---

## Evidence

| # | Action | Screenshots |
|---|--------|------------|
| 1 | Guest listed with user type Guest | <img src="./Screenshots/01-guest-user-type.png" alt="Guest user shown in All users with user type Guest" width="300"/> |
| 2 | Bulk invite CSV template filled in | <img src="./Screenshots/02-bulk-invite-csv.png" alt="Bulk invite CSV template with guest email addresses and redirect URL" width="300"/> |
| 3 | CSV uploaded and validated | <img src="./Screenshots/03-csv-uploaded.png" alt="File uploaded successfully message in Bulk invite users" width="300"/> |
| 4 | Guest invited with PowerShell | <img src="./Screenshots/04-powershell-invitation.png" alt="New-MgInvitation output in PowerShell" width="300"/> |

---

## Step-by-step

### 1. Invite a guest in the portal
In the Entra admin center, went to **Entra ID → Users → All users → New user → Invite external user**, entered an external email address, selected **Review + Invite**, and then **Invite**. In **All users**, the new account showed **Guest** in the **User type** column.

### 2. Invite guests in bulk with a CSV file
In **Users → All users → Bulk operations → Bulk invite**, downloaded the CSV template, added a row for each guest with their email address and a redirection URL, and saved the file. Uploaded it, waited for the **File uploaded successfully** validation message, and selected **Submit**. Checked the outcome under **Bulk operation results**.

### 3. Invite a guest with PowerShell
Opened PowerShell 7, installed the module with `Install-Module Microsoft.Graph -Scope CurrentUser`, and connected with `Connect-MgGraph -Scopes "User.ReadWrite.All"`. Set the invited email address and redirect URL in a parameter block, then ran `New-MgInvitation -BodyParameter $params`. Refreshed **All users** to confirm the new guest.

---

## Troubleshooting
- **Plus signs in email addresses:** Entra ID doesn't support a plus symbol and extra text in an invited address, so I left them out to avoid delivery problems.
- **PowerShell version:** the PowerShell exercise needs version 7.2 or later.
- **Template examples:** the users in the CSV template are examples and don't exist, so I replaced them with addresses I could use.
- **Group addresses:** invitations need an individual's email address, not a group mailbox.

## What I learned
- An invited user is added to the directory right away with the user type Guest, even before they accept the invitation.
- The Bulk invite tool validates the CSV before it will run the job, so errors have to be fixed first.
- Graph PowerShell uses `New-MgInvitation` to invite guests, which makes scripting invitations straightforward.
- Guests can be invited by anyone allowed under the guest invite settings from Lab 04, so the two labs work together.

## Cleanup
Left the guest accounts in place for the remaining labs.
