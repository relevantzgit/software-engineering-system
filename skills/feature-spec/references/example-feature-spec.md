# Example Feature Specification — Self-Service Password Reset

This is a worked example of a finished **draft** produced with the feature-spec template.
It shows the expected depth, tone, and honesty about open items. It is illustrative: the
product, roles, and decisions are invented for the example. Do not copy its content into a
real spec.

What to notice:
- Every story has a happy-path and a "something goes wrong" acceptance criterion.
- Nothing describes the implementation (no endpoints, tokens, schemas, or error codes).
- Unconfirmed content is marked **⚠ provisional** and backed by an open question.
- Sections that do not apply say `N/A — reason` instead of disappearing.

---

# Self-Service Password Reset

| | |
|---|---|
| **Status** | Draft / Unverified |
| **Owner** | Head of Customer Accounts |
| **Platforms** | Both (Web and Mobile) |
| **Last updated** | 2026-12-09 |

## 1. Feature Summary
Customers who forget their password can set a new one themselves from the sign-in screen,
using a link sent to their registered email address. This removes the need to contact
support to regain access to their account.

## 2. Feature Story
- **Problem today** — A forgotten password means calling support. Customers wait, and
  password calls are a large share of support volume.
- **What changes** — Customers reset their own password in a few minutes, at any time,
  on web or mobile.
- **Success measures** — Password-related support contacts fall; most resets that are
  started are completed.

## 3. Personas

| Persona | Description | Main platform |
|---|---|---|
| Customer | Has an account and has forgotten their password | Both |
| Support agent | Helps customers who cannot reset on their own | Web |

## 4. Scope

**In scope**
- Requesting a reset link from the sign-in screen
- Setting a new password from the link
- Telling the customer when their password has changed

**Out of scope**

| Item | Covered by / reason |
|---|---|
| Changing a password while signed in | Account Settings feature |
| Recovering an account when the customer no longer has access to their email | Identity Verification feature |
| Two-step verification | Account Security feature |

## 5. User Stories & Acceptance Criteria

### US-01 — As a customer, I can request a password reset link, so that I can regain access without contacting support
- **Priority:** Must
- **Platform:** Both

| AC | Type | Given | When | Then | Platform |
|---|---|---|---|---|---|
| AC-01 | Happy path | A customer on the sign-in screen | They choose "Forgot password" and enter their registered email | They are told a reset link has been sent, and the email arrives | Both |
| AC-02 | Something goes wrong | A customer enters an email that has no account | They submit the request | They see the same confirmation as AC-01, so the screen does not reveal whether an account exists | Both |

### US-02 — As a customer, I can set a new password from the reset link, so that I can sign in again
- **Priority:** Must
- **Platform:** Both

| AC | Type | Given | When | Then | Platform |
|---|---|---|---|---|---|
| AC-01 | Happy path | A customer opens a valid reset link | They enter a new password that meets the password rules | Their password is changed and they are signed in | Both |
| AC-02 | Something goes wrong | A customer opens a link older than the allowed time (BR-01) | The link opens | They see that the link has expired and can request a new one | Both |
| AC-03 | Something goes wrong | A customer opens a link that has already been used | The link opens | They see that the link is no longer valid and can request a new one | Both |

### US-03 — As a customer, I am told when my password changes, so that I notice if someone else changed it
- **Priority:** Must
- **Platform:** Both

| AC | Type | Given | When | Then | Platform |
|---|---|---|---|---|---|
| AC-01 | Happy path | A customer's password is reset | The reset completes | They receive an email saying the password was changed, with a way to report that it was not them | Both |
| AC-02 | Something goes wrong | The confirmation email cannot be delivered | The reset completes | The reset still succeeds, and the change appears in their account activity | Both |

### US-04 — As a support agent, I can send a customer a reset link, so that I can help customers who are stuck
- **Priority:** Should
- **Platform:** Web

| AC | Type | Given | When | Then | Platform |
|---|---|---|---|---|---|
| AC-01 | Happy path | An agent is viewing a verified customer's account | They choose "Send reset link" | The customer receives the same reset email as US-01 | Web |
| AC-02 | Something goes wrong | The customer's account is locked | The agent chooses "Send reset link" | The agent is told the account must be unlocked first (see Q2) | Web |

## 6. User Journey & Screens

### 6.1 Journey
1. Customer chooses "Forgot password" on the sign-in screen and enters their email.
2. Customer receives an email with a reset link.
3. Customer opens the link and sets a new password.
4. Customer is signed in and receives a "password changed" email.

### 6.2 Screens
| Screen | Stories | Web design | Mobile design | Design status |
|---|---|---|---|---|
| Forgot password | US-01 | [link] | [link] | Ready |
| Set new password | US-02 | [link] | Q3 | Pending |
| Link expired / invalid | US-02 | [link] | Q3 | Pending |

### 6.3 Web & Mobile Delivery
- **What gets built, per platform** — Web: US-01 to US-04; Mobile: US-01 to US-03
- **Differences** — On mobile, the reset link opens the app if it is installed, and the website otherwise.
- **Single-platform items** — US-04 · Web · support tools are web-only · Revisit? N
- **Device features used** — None

## 7. Business Rules
| ID | Rule | Applies to (stories) | Platform | Source decision |
|---|---|---|---|---|
| BR-01 | ⚠ provisional — A reset link can be used once and expires 30 minutes after it is sent | US-02 | Both | Q1 |
| BR-02 | Requesting a new link makes any earlier unused link invalid | US-01, US-02 | Both | Security decision log, Nov 2026 |
| BR-03 | A customer can request at most 5 reset links per hour | US-01 | Both | Security decision log, Nov 2026 |

## 8. Information Captured
| Field | Description | Personal or sensitive? |
|---|---|---|
| Email address | Where the reset link is sent | Yes |
| Reset request time | When the link was requested, used for expiry and limits | No |

## 9. Messages & Errors
| ID | Trigger (story) | Message the user sees | Where (web) | Where (mobile) |
|---|---|---|---|---|
| MSG-01 | US-01 | "If an account exists for that email, we've sent a link to reset your password." | Below the form | Full screen |
| MSG-02 | US-02 | "This link has expired. Request a new one to reset your password." | Page | Full screen |
| MSG-03 | US-02 | "This link has already been used. Request a new one if you still need to reset your password." | Page | Full screen |
| MSG-04 | US-01 | "Too many requests. Please try again in an hour." | Below the form | Banner |

## 10. Notifications
| ID | Trigger | Channel | What it says | On tap / fallback |
|---|---|---|---|---|
| NT-01 | Reset requested (US-01, US-04) | Email | Reset link and how long it is valid | Opens the Set new password screen |
| NT-02 | Password changed (US-03) | Email | Your password was changed, and what to do if it was not you | Opens the report-a-problem page |

## 11. Who Can Do What
| Action | Customer | Support agent | Administrator |
|---|---|---|---|
| Request a reset link | Own only | No | No |
| Send a reset link to a customer | No | Yes | Yes |
| See that a reset happened | Own only | Yes | Yes |

## 12. Dependencies & Assumptions
- **Depends on** — Email delivery service; the account activity log
- **Assumptions** — Every account has a verified email address

## 13. Open Questions
| # | Question | Owner | Blocks | Due |
|---|---|---|---|---|
| Q1 | Is 30 minutes the right expiry for reset links, or does Security require shorter? | Security lead | US-02 | 2026-12-16 |
| Q2 | Can a support agent send a reset link to a locked account, or must it be unlocked first? | Support manager | US-04 | 2026-12-16 |
| Q3 | Mobile designs for the Set new password and Link expired screens | Design lead | US-02 | 2026-12-20 |

## 14. Definition of Ready & Done

**Ready for build** (checked before verification)
- [x] Every story has acceptance criteria, including a "something goes wrong" case
- [ ] Every screen has a design link, or is logged as an open question — logged as Q3
- [x] Business rules, messages, and notifications are written out
- [x] Who-can-do-what is confirmed against the access model
- [x] Personal/sensitive information is flagged in §8
- [ ] No open question blocks a Must story — Q1 and Q3 block US-02
- [x] Platform tagging and §6.3 complete
- [ ] Reviewed with Security, Support, and Design

**Done** (checked at build exit — not a readiness criterion)
- [ ] Behaviour matches every acceptance criterion
- [ ] User-facing wording matches §9
- [ ] Personal information is only visible to the right people
