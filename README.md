# Okta SaaS License Reclaim Report

A read-only PowerShell report that finds **paid SaaS licenses nobody is using**. It compares every Okta app assignment against real SSO sign-ins from the Okta System Log, flags unused or stale assignments, shows *how* each license was granted (directly or through a group), and estimates the monthly and yearly savings.

> **Lab result:** 11 assignments checked → 9 reclaim candidates → **$92/month ($1,104/year)** in possible savings (sample prices).

---

## The problem

Companies pay per seat for SaaS tools, but access is usually granted at onboarding and rarely taken back. People change teams, stop using a tool, or never sign in at all. Most IT teams can't easily answer: *"Who has a license and doesn't use it?"*

Okta already knows both halves of the answer:
- **Who is assigned** to each app (Applications API)
- **Who actually signed in** to each app through SSO (System Log, `user.authentication.sso` events)

This script joins the two.

## How it works

```mermaid
flowchart LR
    A[Okta Apps API<br/>who is assigned] --> D[Join on user + app]
    B[Okta Users API<br/>user status] --> D
    C[System Log API<br/>SSO sign-ins, last 90 days] --> D
    D --> E{Last sign-in?}
    E -->|None in 90 days| F[NEVER USED]
    E -->|Older than StaleDays| G[STALE]
    E -->|Recent| H[ACTIVE]
    F & G --> I[CSV report + savings summary]
```

| Finding | Meaning |
|---|---|
| `NEVER USED (last 90 days)` | Assigned, but no SSO sign-in in the System Log window |
| `STALE (N days)` | Last sign-in is older than `-StaleDays` (default 30) |
| `INACTIVE USER STILL ASSIGNED` | User is suspended or deactivated but still holds the app |
| `ACTIVE` | Signed in recently, so keep the license |

The **AssignedVia** column matters for the fix: a `Direct` assignment is removed on the app, but a `Group` assignment must be removed by taking the user out of the group. Otherwise the license comes right back.

## Tech used

- Okta Integrator (developer) org: Universal Directory, groups, app assignments, System Log
- Okta Management API: `/api/v1/users`, `/api/v1/apps`, `/api/v1/apps/{id}/users`, `/api/v1/logs`
- PowerShell 7 (`Invoke-RestMethod -FollowRelLink` for paging)

---

## Lab build, step by step

### 1. Set up "paid" apps and assignments

I created three bookmark apps to stand in for paid SaaS tools and assigned them two different ways.

| App | Assigned to | How |
|---|---|---|
| Figma (Lab) | Maya Lopez, Sara Kim | **Group:** `Design` |
| Zoom (Lab) | Maya, Sara, Tom Chen, Raj Patel | Direct |
| Salesforce (Lab) | Tom Chen, Raj Patel | Direct |

Figma is assigned to the `Design` group, not to individual people:

<img width="1830" height="918" alt="Screenshot 2026-12-12 at 15 40 55" src="https://github.com/user-attachments/assets/6a515952-e89f-4819-800a-da0f55b9ed45" />

So both designers inherit the app with type **Group**:

<img width="1101" height="759" alt="Screenshot 2026-12-12 at 15 41 35" src="https://github.com/user-attachments/assets/5947237d-b87d-4674-a933-7262b6a33ab6" />

Zoom is assigned to all four users directly:

<img width="1156" height="805" alt="Screenshot 2026-12-12 at 15 42 37" src="https://github.com/user-attachments/assets/0787e8ce-82dc-40f3-b9be-1d34abf55026" />

Salesforce is assigned directly to Tom and Raj:

<img width="1693" height="898" alt="Screenshot 2026-12-12 at 15 43 35" src="https://github.com/user-attachments/assets/3e01e9e0-2955-4ac7-a8eb-27180990c569" />

### 2. Create real usage

In private browser windows I signed in as two users and opened only some of their apps, so the report would have both used and unused licenses to find:
- **Raj** opened Salesforce (not Zoom)
- **Maya** opened Figma (not Zoom)
- **Sara** and **Tom** opened nothing

<img width="859" height="315" alt="Screenshot 2026-12-12 at 15 47 07" src="https://github.com/user-attachments/assets/4bf78230-8ae2-4104-b462-6e97fce8d12c" />

<img width="1702" height="704" alt="Screenshot 2026-12-12 at 15 51 01" src="https://github.com/user-attachments/assets/9f5afd57-1dcc-46c9-acdf-28eb687ed73e" />

### 3. Confirm the sign-ins in the System Log

Filter: `eventType eq "user.authentication.sso"`. Each app launch is logged as **User single sign on to app → SUCCESS**, with the user and the app instance ID as targets.

<img width="1684" height="987" alt="Screenshot 2026-12-12 at 15 53 04" src="https://github.com/user-attachments/assets/fe0a1425-136b-47dd-b555-521295d55aab" />

> **Note:** For bookmark apps the target's display name shows as the generic "Bookmark App," not "Figma (Lab)." That's why the script matches sign-ins to apps by **app ID**, never by name.

### 4. Create a short-lived API token

Security → API → Tokens → **Create token** (`license-report-readonly`).

<img width="1685" height="934" alt="Screenshot 2026-12-12 at 15 54 40" src="https://github.com/user-attachments/assets/3c40b16f-0980-4a1b-b965-84034f53406d" />

The token value is shown once. It's redacted here and was never saved to a file or committed.

<img width="1013" height="715" alt="Screenshot 2026-12-12 at 15 55 44" src="https://github.com/user-attachments/assets/af4b840b-88fd-49d0-9d60-614f4f21dcd8" />

It is loaded into the session as an environment variable with masked input, so it never appears in the script, the terminal history, or the repo:

```powershell
$env:OKTA_API_TOKEN = Read-Host "Okta API token" -MaskInput
```

<img width="654" height="43" alt="Screenshot 2026-12-12 at 16 03 09" src="https://github.com/user-attachments/assets/058acef3-01ee-40f0-bcf5-b4804f4aa9e1" />

### 5. Run the report

```powershell
./Get-OktaLicenseReclaim.ps1 -OktaDomain "integrator-XXXXXXX.okta.com" -StaleDays 30 `
  -MonthlyCost @{ "Figma (Lab)" = 15; "Zoom (Lab)" = 13; "Salesforce (Lab)" = 25 }
```

The script reads all users, all active apps (skipping Okta's built-in ones), and 90 days of SSO events, then checks every assignment:

<img width="878" height="576" alt="Screenshot 2026-12-12 at 16 04 01" src="https://github.com/user-attachments/assets/9f71a611-405b-43e1-9a8e-0c5def4ea94b" />

**Result:** 21 apps and 11 assignments checked, **9 reclaim candidates**, and **$92/month ($1,104/year)** in possible savings.

### 6. Review the CSV

<img width="1429" height="397" alt="Screenshot 2026-12-12 at 16 08 23" src="https://github.com/user-attachments/assets/4326e41b-418d-410a-95ba-a03c1f5cc781" />

What the report found:
- **Figma:** Maya is `ACTIVE`; Sara has **never used** it. Her license comes from the `Design` group, so the fix is a group change.
- **Salesforce:** Raj is `ACTIVE`; Tom has never used it.
- **Zoom:** **4 of 4** licenses unused. Nobody has opened it, so the whole subscription is worth questioning.
- **Tom Chen** shows `PASSWORD_EXPIRED`: he never finished account setup but still holds two paid licenses. That's a common real-world gap, where accounts are provisioned before the person starts or the start falls through.
- Older lab apps (NovaLab IT Portal, OIN Submission Tester, Workflows OAuth) also appear. They aren't paid tools, which is why the cost column is blank. See "What I'd improve."

### 7. Reclaim a license the right way

Because Maya's Figma access came from a group, removing her from the app directly wouldn't stick. I removed her from the **Design** group instead:

<img width="1248" height="778" alt="Screenshot 2026-12-12 at 16 14 32" src="https://github.com/user-attachments/assets/bd433dc3-b43a-4710-826e-4a8c75cc5f51" />

Then I ran the report again. Maya's Figma license is gone, and Maya's active license is untouched:

<img width="1402" height="385" alt="Screenshot 2026-12-12 at 16 16 09" src="https://github.com/user-attachments/assets/8765310e-5dbd-4fe0-93a5-9b4648de321a" />

### 8. Revoke the token

The token was only needed for this run, so I revoked it right away. Okta API tokens carry the creating admin's permissions, so leaving them active is a standing risk.

<img width="1128" height="739" alt="Screenshot 2026-12-12 at 16 16 51" src="https://github.com/user-attachments/assets/d90ee0a1-d123-4dd1-87df-78062089275e" />

---

## Limitations (being honest)

- **Okta only sees SSO sign-ins.** If someone uses an app's mobile app, a local password, or a long-lived session, Okta may not log it. Before removing access, confirm with the app's own usage data or check with the app owner.
- **90-day window.** Okta keeps System Log data for 90 days, so "never used" means "not in the last 90 days."
- **Report only.** The script changes nothing. Removal is a human decision.

## What I'd do in production

- **Approval step:** Send each app owner their list and remove access only after they approve. Keep the CSV as the audit record.
- **Least-privilege access:** Run the script with a dedicated **read-only admin** service account, or an **OAuth 2.0 service app** with `okta.users.read`, `okta.apps.read` and `okta.logs.read` scopes, instead of a personal API token.
- **Scope to paid apps:** Add an allow-list of paid apps so internal or OIDC apps don't show up as noise.
- **Schedule it:** Run it monthly and send the summary to IT and Finance. Track savings over time.
- **Combine with offboarding:** Pair it with lifecycle automation so leavers lose licenses on day one, and this report catches what's left over.

## Security notes

- No tokens, secrets or real company data are stored in this repo.
- The API token was entered with masked input, kept only in memory, and revoked after use.
- All users and apps are test accounts in an Okta Integrator (developer) org.
