# Conditional Access: MFA, Legacy Auth Block and Break Glass

> **Loom walkthrough (5 min):** _link coming soon_

**Lab 4 of the Lakeview Health identity series.**

**The problem:** Lakeview Health's staff now sign in to the cloud ([Lab 2](https://github.com/jasonroland-tech/hybrid-identity-lab)), but a password alone protects every account. Old mail protocols can't do MFA at all, so attackers use them for password spraying. Turning on strict policies carelessly could also lock every admin out of the tenant.

**What I built:** two Conditional Access policies, MFA for every sign in and a block on legacy authentication, rolled out the safe way: report only, What If testing, then on. Two cloud only break glass Global Admins are excluded through a single group so the tenant can never be locked out.

**Outcome:** every user is challenged for MFA, legacy protocols are blocked, the emergency accounts are verified as excluded, and both policies are exported as JSON.

| | |
| --- | --- |
| **Tools** | Microsoft Entra Conditional Access, What If tool, report only mode, Microsoft Authenticator, Entra roles, Microsoft Graph PowerShell |
| **Skills** | Zero Trust policy design, safe rollout, emergency access planning, naming standards, policy as code, admin role assignment |
| **Time** | About 1 hour |

---

## Architecture

```mermaid
flowchart LR
    U["Every sign in"] --> CA{"Conditional Access"}
    CA -- "CA001: all users, all resources" --> MFA["Require MFA"]
    CA -- "CA002: legacy clients" --> BLK["Block"]
    BG["bg-admin01, bg-admin02<br/>in CA-Exclude-BreakGlass"] -. "excluded from every policy" .-> CA
```

**Policies**

| Policy | Users | Resources | Condition | Control |
| --- | --- | --- | --- | --- |
| [`CA001-AllUsers-RequireMFA`](policies/CA001-AllUsers-RequireMFA.json) | All users, except `CA-Exclude-BreakGlass` | All resources | Any client | Require MFA |
| [`CA002-AllUsers-BlockLegacyAuth`](policies/CA002-AllUsers-BlockLegacyAuth.json) | All users, except `CA-Exclude-BreakGlass` | All resources | Exchange ActiveSync and other clients | Block |

Naming standard: `CA<number>-<who>-<what>`, so a long policy list stays readable.

---

## Prerequisites

| Need | Details |
| --- | --- |
| License | Microsoft Entra ID P1 or P2 (a trial works) |
| Role | Conditional Access Administrator or Global Administrator |
| Test user | A normal user with an authenticator app, to prove MFA with a real sign in |
| Break glass | Two cloud only accounts with long passwords stored offline, created **before** any policy |
| Security defaults | Turned off, since Conditional Access replaces them |

## Naming conventions

| Item | Pattern | Example |
| --- | --- | --- |
| Policies | `CA<number>-<who>-<what>` | `CA001-AllUsers-RequireMFA` |
| Break glass accounts | `bg-admin<number>` | `bg-admin01` |
| Exclusion group | `CA-Exclude-<reason>` | `CA-Exclude-BreakGlass` |

---

## How it works

### 1. Create the break glass accounts first
`bg-admin01` and `bg-admin02` are cloud only, on the `.onmicrosoft.com` domain, permanent Global Administrators with MFA registered. Both live in `CA-Exclude-BreakGlass`, and every policy excludes that one group. Replacing an account means editing one group, not every policy.

<img src="screenshots/02-breakglass-members.png" width="850" alt="CA-Exclude-BreakGlass group with two break glass accounts">

<img src="screenshots/01-ca-exclude-breakglass-group.png" width="850" alt="Policy excluding the CA-Exclude-BreakGlass group">

### 2. Build the policies in report only mode
CA001 requires MFA for all users on all resources. CA002 blocks Exchange ActiveSync and other legacy clients. Both started in **report only**, logging what they would do without enforcing anything.

The exported policy ([`policies/CA001-AllUsers-RequireMFA.json`](policies/CA001-AllUsers-RequireMFA.json)), trimmed to the parts that matter:

```json
{
  "displayName": "CA001-AllUsers-RequireMFA",
  "conditions": {
    "users": {
      "includeUsers": ["All"],
      "excludeGroups": ["<CA-Exclude-BreakGlass group id>"]
    },
    "applications": { "includeApplications": ["All"] },
    "clientAppTypes": ["all"]
  },
  "grantControls": { "operator": "OR", "builtInControls": ["mfa"] }
}
```

<img src="screenshots/03-ca001-require-mfa.png" width="850" alt="CA001 grant control: require multifactor authentication">

<img src="screenshots/04-policies-list.png" width="850" alt="Conditional Access policies list">

### 3. Test with What If before turning anything on

| Test | Expected | Result |
| --- | --- | --- |
| Ava Adams, browser | CA001 applies (MFA) | ✅ |
| Ava Adams, legacy client | CA001 and CA002 apply (blocked) | ✅ |
| Break Glass Admin 01, legacy client | Neither applies, reason "Users and groups" | ✅ |

<img src="screenshots/05-whatif-browser-mfa-applies.png" width="850" alt="What If: browser sign in gets CA001">

<img src="screenshots/06-whatif-legacy-client-blocked.png" width="850" alt="What If: legacy client blocked by CA002">

<img src="screenshots/07-whatif-breakglass-excluded.png" width="850" alt="What If: break glass account excluded from both policies">

### 4. Turn them on and prove it with a real sign in

<img src="screenshots/08-ca001-on.png" width="850" alt="CA001 switched on">

<img src="screenshots/09-ca002-on.png" width="850" alt="CA002 switched on">

A real sign in as a test user was stopped and asked to register Microsoft Authenticator.

<img src="screenshots/10-mfa-enforced-real-signin.png" width="850" alt="Real sign in prompted to set up MFA">

### Bonus: assigning and testing an admin role
Assigned Chris Green the **Application Administrator** role, confirmed he could manage enterprise apps, then removed it (SC-300 lab 01).

<img src="screenshots/admin-roles-1-chris-app-admin-role.png" width="850" alt="Chris Green assigned Application Administrator">

<img src="screenshots/admin-roles-2-chris-tests-role.png" width="850" alt="Chris using the role in the app gallery">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Break glass | Two cloud only Global Admins, excluded through one group | ✅ |
| Safe rollout | Report only, then What If, then on | ✅ |
| MFA | Browser sign in requires MFA | ✅ |
| Legacy auth | Legacy clients blocked | ✅ |
| Exclusion | Break glass account not affected by either policy | ✅ |
| Real sign in | Test user forced to register Authenticator | ✅ |
| Policy as code | Both policies exported as JSON in [`policies/`](policies) | ✅ |

---

## Verification checklist

- [x] Two break glass accounts exist and are in `CA-Exclude-BreakGlass`
- [x] Both policies exclude the break glass group
- [x] Policies ran in report only mode first
- [x] What If showed MFA for a normal user and no policy for break glass
- [x] Real sign in prompted for MFA
- [x] Legacy authentication blocked

---

## Troubleshooting and lessons learned

- **Security defaults and Conditional Access are either/or.** Defaults must be off before you can build policies.
- **Exclusions get audited.** One policy briefly excluded a single user as well as the break glass group. I removed it: admin accounts should get MFA, not skip it.
- **Sign in logs lag.** An interrupted MFA registration can take several minutes to appear. The What If tool and the policy's own state are faster proof.

---

## Cleanup

Keep the policies on as long as the tenant is in use. Before deleting the tenant or ending the trial:

1. Set each policy to **Off** (or delete it), so nobody is locked out when the license ends.
2. Keep the break glass accounts until the very end; they're your way back in.

## What I'd do in production

- **Phishing resistant MFA for admins** with an authentication strength that requires passkeys or FIDO2.
- **Alert on any break glass sign in**, and store their FIDO2 keys in separate secure places.
- **Review the exclusion group on a schedule**, ideally with an access review ([Lab 9](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab)).
- **Add device and risk based policies:** require compliant devices for sensitive apps and block high risk sign ins.

More detail: [build log](docs/build-log.md).

---

## Lakeview Health identity lab series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | **entra-conditional-access-lab** (this repo) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

All names and data are fictional; tenant details are redacted.
