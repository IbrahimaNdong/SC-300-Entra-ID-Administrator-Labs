# Lab 03 – Assigning Licenses Using Group Membership

**Skills:** Group management · Group-based licensing · Dynamic membership rules · Microsoft 365 groups  
**Tools:** Microsoft Entra admin center · Microsoft 365 admin center  
**Based on:** [Microsoft SC-300 Lab 03](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_03_AssignLicensesToUsersByGroupMembershipAAD.html) (write-up, screenshots, and notes are my own)

> **Result:** A user with no license gained access to the Office apps after I assigned a license to a security group they belonged to, without changing the user account. A dynamic group then filled its own membership from a rule.

---

## Objective
Create security, Microsoft 365, and dynamic groups in Microsoft Entra ID, and use a security group to assign a license to its members.

## Why it matters
Assigning licenses and access to groups scales better than doing it user by user. When someone joins or leaves a group, their access changes automatically, which means less manual work and fewer forgotten permissions.

## What I built
- A security group (`sg-SC300-O365`) with one member and an Office license assigned to the group
- A test of the member's access before and after the license
- A Microsoft 365 group (Northwest Sales) with assigned members
- A dynamic security group (`SC300-myDynamicGroup`) that adds users from a rule

---

## Evidence

| # | Action | Screenshots |
|---|--------|------------|
| 1 | Member before the license: no Office apps | <img src="./Screenshots/01-user-no-license.png" alt="Office page showing no license for the user" width="300"/> |
| 2 | Security group created with the user as a member | <img src="./Screenshots/02-security-group-created.png" alt="Security group sg-SC300-O365 in All groups" width="300"/> |
| 3 | License assigned to the group in the Microsoft 365 admin center | <img src="./Screenshots/03-license-assigned-to-group.png" alt="Office license assigned to the security group" width="300"/> |
| 4 | License shown on the group in Entra | <img src="./Screenshots/04-group-license-entra.png" alt="Licenses page of the security group in Entra" width="300"/> |
| 5 | Member after the license: Office apps available | <img src="./Screenshots/05-user-with-license.png" alt="Office page showing apps available to the user" width="300"/> |
| 6 | Microsoft 365 group created | <img src="./Screenshots/06-m365-group-created.png" alt="Northwest Sales Microsoft 365 group in All groups" width="300"/> |
| 7 | Dynamic membership rule | <img src="./Screenshots/07-dynamic-rule.png" alt="Dynamic membership rule syntax for the group" width="300"/> |
| 8 | Dynamic group members populated | <img src="./Screenshots/08-dynamic-members.png" alt="Members of the dynamic group" width="300"/> |
| 9 | Guest-only and member-only rules saved | <img src="./Screenshots/09-guest-member-rules.png" alt="Dynamic rules for guest users and member users" width="300"/> |

---

## Step-by-step

### 1. Check the user before the license
Signed in to Office as a test user in a private window and confirmed it showed no Office apps because the account had no license.

### 2. Create a security group
In **Entra ID → Groups → All groups → New group**, created a **Security** group named `sg-SC300-O365` with **Assigned** membership, made my admin account the owner, and added the test user as a member.

### 3. Assign a license to the group
Group licenses are assigned in the Microsoft 365 admin center. Went to **Billing → Licenses**, opened the Office 365 license, chose **Assign licenses**, and selected the group. Back in Entra, the group's **Licenses** page showed the license once it had processed.

### 4. Confirm the user's access
Signed in to Office as the test user again. The Office apps were now available.

### 5. Create a Microsoft 365 group
Created a **Microsoft 365** group named Northwest Sales with **Assigned** membership, my admin account as owner, and two members.

### 6. Create a dynamic group
Created a **Security** group named `SC300-myDynamicGroup` with **Dynamic User** membership. In **Add dynamic query**, I edited the rule syntax to `user.objectId -ne null`, saved, and created the group. After a short wait, its **Members** page listed the tenant's users.

### 7. Try other rules
Tried a rule for guests only, `(user.objectId -ne null) and (user.userType -eq "Guest")`, and a matching rule for members only with `"Member"`. Both saved once the quotation marks were typed as straight quotes.

---

## Troubleshooting
- **Group licenses:** adding or removing licenses is done in the Microsoft 365 admin center, not in Entra.
- **Delays:** the license on the group and the user's Office access can take a few minutes to appear, and dynamic group members can take up to 15 minutes.
- **Invalid operator error on a dynamic rule:** property names are case sensitive. `user.objectId` and `user.userType` need the capital I and capital T.
- **Guest and member rules failed to save:** the quotation marks around `Guest` and `Member` were curly quotes from the lab page. Retyping them as straight quotes fixed both rules.

## What I learned
- A license assigned to a group is inherited by every member, so one assignment covers many users.
- Security groups control access and licensing, while Microsoft 365 groups also provide shared collaboration tools.
- A dynamic group updates its own membership from a rule, so nobody has to add or remove members by hand.
- The rule `user.objectId -ne null` matches every user, including guests, so narrow it when you only want one type.
- Rule syntax is strict: straight quotes, exact capitalization, and spaces around operators all matter.

## Cleanup
Left the groups and the group license in place for later labs.
