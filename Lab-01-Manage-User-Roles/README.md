# Lab 01 – Manage User Roles in Microsoft Entra ID

**Skills:** User lifecycle management · Role-based access · Least privilege · Bulk provisioning · Licensing  
**Tools:** Microsoft Entra admin center · Microsoft 365 admin center · Microsoft Graph PowerShell  
**Based on:** [Microsoft SC-300 Lab 01](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_01_ManageUserRoles.html) (write-up, screenshots, and notes are my own)

> **Result:** A new user had no admin rights. After I assigned the Application Administrator role, they could create enterprise applications. After I removed it, they could not.

---

## Objective
Create and manage users in Microsoft Entra ID, control what they can do through admin roles, and handle the user lifecycle: bulk creation, deletion and recovery, and licensing.

## Why it matters
Admins should give people only the access their job needs, and take it back when they don't need it. This lab practices that on a small scale.

## What I built
- A cloud-only test user (Chris Green) with no admin rights
- A role assignment (Application Administrator), tested and then removed
- Users created in bulk from a CSV file and with PowerShell
- A deleted user, restored from the Deleted users list
- A license assigned to a user

---

## Evidence

| # | Action | Screenshot |
|---|--------|------------|
| 1 | User created | <img src="./Screenshots/01-user-creation.png" alt="New user created in Entra ID" width="300"/> |
| 2 | Before role: app creation unavailable | <img src="./Screenshots/02-AppCreation-Unavailable.png" width="300"/> |
| 3 | Application Administrator assigned | <img src="./Screenshots/03-Admin-Role-Assigned.png" width="300"/> |
| 4 | After role: app creation available | <img src="./Screenshots/04-application-role-available.png" width="300"/> |
| 5 | Role removed | <img src="./Screenshots/05-App-Role-Removed.png" width="300"/> |
| 6 | Bulk create with CSV | <img src="./Screenshots/06-Bulk-Create-with-csv.png" width="300"/> <img src="./Screenshots/06-users-bulk-created.png" alt="Users were created" width="250"/> |
| 7 | Bulk create with PowerShell | <img src="./Screenshots/07-Bulk-create-with-powershell.png" width="300"/> |
| 8 | User deleted, then restored | <img src="./Screenshots/08-user-deleted-then-restored.png" width="300"/> |
| 9 | License assigned | <img src="./Screenshots/09-license-assigned.png" width="300"/> |

---

## Step-by-step

### 1. Create a user and test their access
Created Chris Green in **Users → All users → New user**, signed in as him in a private window, and confirmed **Create your own application** was unavailable.

### 2. Assign the Application Administrator role
Added the role from Chris's **Assigned roles** page, with a justification. Signing in again, the application option was now available.

### 3. Remove the role
Removed the assignment from **Roles and administrators → Application administrator → Assignments**.

### 4. Bulk create users
- **CSV:** downloaded the template in **Bulk operations → Bulk create**, filled it in, and uploaded it.
- **PowerShell:** connected with `Connect-MgGraph -Scopes "User.ReadWrite.All"` and created users with `New-MgUser`.

### 5. Delete and restore a user
Deleted a user, then restored them from **Deleted users**. Deleted users remain recoverable for 30 days.

### 6. Assign a license
Set a usage location, then assigned a license from the Microsoft 365 admin center and confirmed it in Entra.

---

## Troubleshooting
- **PowerShell error on `New-MgUser`:** a stray character in the user principal name caused the failure. Removing it fixed the command.
- **CSV loop created empty values:** I wrote `$_DisplayName` instead of `$_.DisplayName`. Adding the dot fixed it.
- **License assignment:** requires a usage location on the user first.

*(Edit this list so it matches what actually happened to you.)*

## What I learned
- New users have no admin rights until a role is assigned.
- Roles can be added and removed without deleting the account.
- Graph PowerShell is the current method. The older AzureAD and MSOnline modules are deprecated.

## Cleanup
Removed the role assignment and deleted the test users after taking screenshots.
