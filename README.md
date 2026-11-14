# Entra Conditional Access Lab: MFA, legacy auth block and break glass

> **Loom walkthrough (5 min):** _link coming soon_

Lab 4 of 5. I protected the Lakeview Health tenant with two Conditional Access policies, rolled them out the safe way (report only, What If, then on), and made sure two emergency access accounts can never be locked out.

## What this proves

| Skill | Evidence |
| --- | --- |
| Conditional Access design | Policies with a naming standard, scoped to all users and all resources |
| Zero Trust basics | MFA for every sign in; legacy protocols that cannot do MFA are blocked |
| Safe rollout | Report only mode and What If testing before enforcement |
| Emergency access | Two cloud only break glass Global Admins, excluded through one group |
| Policy as code | Both policies exported as JSON in [`policies/`](policies) |
| Admin roles | Assigned, tested and removed a directory role (SC-300 lab 01) |

## Policies

| Policy | Users | Resources | Condition | Control |
| --- | --- | --- | --- | --- |
| [`CA001-AllUsers-RequireMFA`](policies/CA001-AllUsers-RequireMFA.json) | All users, except `CA-Exclude-BreakGlass` | All resources | Any client | Require MFA |
| [`CA002-AllUsers-BlockLegacyAuth`](policies/CA002-AllUsers-BlockLegacyAuth.json) | All users, except `CA-Exclude-BreakGlass` | All resources | Exchange ActiveSync and other clients | Block |

Naming standard: `CA<number>-<who>-<what>`, so a long policy list stays readable.

## Break glass accounts

- `bg-admin01` and `bg-admin02`: cloud only, on the `.onmicrosoft.com` domain, permanent Global Administrator, MFA registered.
- Both live in `CA-Exclude-BreakGlass`, and every policy excludes that one group. Replacing an account means editing one group, not every policy.

![Break glass group](screenshots/02-breakglass-members.png)

## Rollout

1. **Report only.** Both policies logged what they would do without enforcing anything.
2. **What If tests:**

| Test | Expected | Result |
| --- | --- | --- |
| Ava Adams, browser | CA001 applies (MFA) | ✅ |
| Ava Adams, legacy client | CA001 and CA002 apply (blocked) | ✅ |
| Break Glass Admin 01, legacy client | Neither applies, reason "Users and groups" | ✅ |

![Legacy blocked](screenshots/06-whatif-legacy-client-blocked.png)
![Break glass excluded](screenshots/07-whatif-breakglass-excluded.png)

3. **On.** A real sign in as a test user was stopped and asked to register Microsoft Authenticator.

![MFA enforced](screenshots/10-mfa-enforced-real-signin.png)

## Lessons learned

- **Security defaults and Conditional Access are either/or.** Defaults must be off before you can build policies.
- **Exclusions get audited.** One policy briefly excluded a single user as well as the break glass group. I removed it: admin accounts should get MFA, not skip it.
- **Sign in logs lag.** An interrupted MFA registration can take several minutes to appear. The What If tool and the policy's own state are faster proof.

## Next steps in production

- Use an **authentication strength** that requires phishing resistant MFA (passkeys, FIDO2) for admins.
- Alert on any break glass sign in, and store their FIDO2 keys in separate places.
- Review the exclusion group on a schedule.

## Lakeview Health identity lab series

A mock hospital built step by step. Each lab is its own repo with a short Loom walkthrough.

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | **entra-conditional-access-lab** (this repo) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
