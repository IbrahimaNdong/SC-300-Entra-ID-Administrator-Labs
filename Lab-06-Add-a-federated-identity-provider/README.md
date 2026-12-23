# Lab 06 – Add a Federated Identity Provider (Google)

**Skills:** Identity federation · External identities · OAuth 2.0 · B2B collaboration · Troubleshooting  
**Tools:** Microsoft Entra admin center · Google Cloud Console  
**Based on:** [Microsoft SC-300 Lab 06](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_06_AddFederatedIdentityProvider.html) (write-up, screenshots, and notes are my own)

> **Result:** I set up Google as an identity provider for the tenant, invited a Gmail user as a guest, and the guest signed in with their Google account without creating a separate Microsoft password.

---

## Objective
Connect Google to Microsoft Entra ID as an external identity provider so that guest users can sign in with the Google accounts they already have.

## Why it matters
Vendors and partners already have their own identities. Federation lets them use those, which means fewer new passwords to manage and a simpler sign-in for guests, while the tenant still controls who gets invited and what they can access.

## What I built
- A Google Cloud project with an OAuth consent screen and a web application OAuth client
- Authorized redirect URIs for Microsoft Entra, and the `microsoftonline.com` domain added to the branding settings
- A Gmail test user added to the consent screen audience
- Google added as an identity provider in Entra, using the client ID and secret
- A guest invitation sent to the Gmail account, and a Google sign-in to the tenant

---

## Evidence

| # | Action | Screenshots |
|---|--------|------------|
| 1 | OAuth client created with redirect URIs | <img src="./Screenshots/01-oauth-client-redirect-uris.png" alt="Google OAuth client with authorized redirect URIs for Microsoft Entra" width="300"/> |
| 2 | Test user added to the audience | <img src="./Screenshots/02-test-user-added.png" alt="Test user listed in the Google OAuth audience" width="300"/> |
| 3 | Authorized domain added to branding | <img src="./Screenshots/03-authorized-domain.png" alt="microsoftonline.com added as an authorized domain" width="300"/> |
| 4 | Google added as an identity provider in Entra | <img src="./Screenshots/04-google-identity-provider.png" alt="Google listed in All identity providers" width="300"/> |
| 5 | Guest invitation sent | <img src="./Screenshots/05-guest-invited.png" alt="External user invitation for the Gmail account" width="300"/> <img src="./Screenshots/05-guest-invited-2.png" alt="Invitation email received in the Gmail inbox" width="300"/> |
| 6 | Signed in with Google | <img src="./Screenshots/06-google-sign-in.png" alt="Google sign-in completed and My Apps page open" width="300"/> |

---

## Step-by-step

### 1. Create the Google project and OAuth client
In the Google Cloud Console, created a project, configured the **OAuth consent screen** with an external audience, and created an **OAuth client** of type **Web application**. Added `https://microsoftonline.com` as an authorized JavaScript origin, and added three authorized redirect URIs: `https://login.microsoftonline.com`, the same host with `/te/<tenant ID>/oauth2/authresp`, and with `/te/<tenant name>.onmicrosoft.com/oauth2/authresp`. Saved the client ID and client secret.

### 2. Add a test user
In the project's **Audience** page, added the Gmail account as a test user.

### 3. Add the authorized domain
In **Branding**, added `microsoftonline.com` under **Authorized domains** and entered a developer contact email.

### 4. Add Google in Entra
In the Entra admin center, went to **Entra ID → External Identities → All identity providers**, selected **+ Google**, entered the client ID and client secret, and saved.

### 5. Invite the Gmail user
In **Users → All users → New user → Invite external user**, entered the Gmail address and sent the invitation.

### 6. Accept the invitation and sign in
In a private browser window, opened the invitation email and selected **Accept invitation**. Signed in with the Google account, accepted the permissions request, and landed on My Apps. As an extra check, went to `login.microsoftonline.com`, chose **Sign-in options → Sign in to an organization**, entered the tenant domain, and signed in with Google.

---

## Troubleshooting
- **Google error `redirect_uri_mismatch`:** the redirect URI I registered in Google used different capitalization than the one Entra sent, because I typed the tenant name with a capital letter. The error details page shows the exact `redirect_uri` that was sent. Registering that address exactly, in lowercase, fixed the sign-in.
- **Google changes take time:** edits to the OAuth client can take a few minutes to apply, so I waited and retried in a new private window.
- **Passkeys and the lab VM:** an account with passkeys enabled can't finish sign-in inside a lab VM, so use a private browser outside it.

## What I learned
- Federation depends on exact values. A single character or capitalization difference in a redirect URI makes Google reject the request.
- The Google side needs an OAuth client, redirect URIs, and a test user, and the Entra side only needs the client ID and secret.
- Without federation, a Gmail guest would be sent a separate verification email. With it, they sign in with Google directly.
- The client secret is a credential, so it has to be kept out of screenshots and repositories.

## Cleanup
Removed the Google identity provider, the guest account, and the Google Cloud project after the lab.
