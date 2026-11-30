# Lab 02 – Working with Tenant Properties in Microsoft Entra ID

**Skills:** Tenant configuration · Custom domains · Tenant identification · Privacy settings  
**Tools:** Microsoft Entra admin center · Microsoft 365 admin center  
**Based on:** [Microsoft SC-300 Lab 02](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_02_WorkingWithTenantProperties.html) (write-up, screenshots, and notes are my own)

> **Result:** I added a subdomain to the tenant, renamed the tenant and set its technical contact, and published a privacy contact and privacy statement that users can open from their My Account page.

---

## Objective
Find and update the properties that identify and describe a Microsoft Entra tenant: its domains, display name, technical contact, tenant ID, and privacy information.

## Why it matters
These settings are the first thing users and guests see about an organization. A correct tenant name, domain, and privacy contact help people trust the invitations and sign-in prompts they receive, and tell Microsoft who to contact about the tenant.

## What I built
- A `sales` subdomain under the tenant's `onmicrosoft.com` domain
- A new tenant display name (Contoso Marketing) and a technical contact
- A reviewed set of tenant details: country or region, location, and tenant ID
- A global privacy contact and a privacy statement URL
- A check of the privacy statement from a user's My Account page

---

## Evidence

| # | Action | Screenshots |
|---|--------|------------|
| 1 | Subdomain added in the Microsoft 365 admin center | <img src="./Screenshots/01-subdomain-added.png" alt="Sales subdomain added to the tenant" width="300"/> |
| 2 | Tenant name and technical contact updated | <img src="./Screenshots/02-Tenant-name-contact.png" alt="Tenant properties with new name and technical contact" width="300"/> |
| 3 | Country or region and location reviewed | <img src="./Screenshots/03-country--location.png" alt="Country or region and location in tenant properties" width="300"/> |
| 4 | Tenant ID located | <img src="./Screenshots/04-Tenant-id.png" alt="Tenant ID in tenant properties, partly hidden" width="300"/> |
| 5 | Privacy contact and statement URL saved | <img src="./Screenshots/05-privacy-info-saved.png" alt="Privacy contact and privacy statement URL saved" width="300"/> |
| 6 | Privacy statement viewed from My Account | <img src="./Screenshots/06-privacy-statement-viewed.png" alt="Organization privacy statement opened from My Account" width="300"/> |

---

## Step-by-step

### 1. Add a custom subdomain
In the Entra admin center, went to **Entra ID → Domain names → Add custom domain** and entered a `sales` subdomain in front of the `onmicrosoft.com` name. Entra blocked it and pointed me to the Microsoft 365 admin center, where I added it under **Domains → Add domain** and selected **Use this domain**. I did not set up DNS.

### 2. Change the tenant name and technical contact
Opened **Entra ID → Overview → Properties**, changed the **Name** to Contoso Marketing, set the **Technical contact** to my Global Administrator account, and saved. The new name showed immediately.

### 3. Review country or region, location, and tenant ID
On the same **Properties** page, reviewed **Country or region** and **Location**, and located the **Tenant ID**.

### 4. Add privacy information
On the **Properties** page, set the **Global privacy contact** and the **Privacy statement URL**, then saved.

### 5. Check the privacy statement as a user
From the profile menu, chose **View account**, then **Settings & Privacy → Privacy**, and opened the organization's privacy statement under **Organization's notice**.

---

## Troubleshooting
- **Subdomain blocked in Entra:** managing `onmicrosoft.com` domains isn't allowed in the Entra admin center. Using the Microsoft 365 admin center instead worked.

## What I learned
- Subdomains of the `onmicrosoft.com` domain are added in the Microsoft 365 admin center, not in Entra.
- Country or region is set when the tenant is created and can't be changed afterward.
- Without a privacy contact and statement, external guests see a message that the organization hasn't provided terms to review.
- The tenant ID uniquely identifies the tenant and is needed in later labs.

## Cleanup
Left the tenant name and privacy settings in place for the remaining labs.
