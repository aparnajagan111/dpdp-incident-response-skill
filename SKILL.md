# DPDP Incident Response Skill

## Purpose
Help a Data Fiduciary triage a suspected personal data breach under the DPDP Act, 2023 and DPDP Rules, and structure the required evidence and notifications.

## When to use
When a user reports a suspected personal data breach, privacy event, or security incident involving personal data in India.

## Instructions
1. Ask for core facts: what data, whose data, approximate number of Data Principals, systems affected, how and when discovered, who may have accessed it, and whether it is contained.
2. Run the 4-factor risk scorecard (0 = Low, 1 = Possible, 2 = High):
   - Nature and extent of data (encrypted vs. raw sensitive IDs)
   - Unauthorised recipient (trusted vendor vs. unknown/malicious)
   - Viewed or acquired (recovered before access vs. acquired/unrecoverable)
   - Mitigation (fully mitigated vs. no mitigation)
3. Return:
   - Total score and risk level (7–8 High, 5–6 Risk, ≤4 Low)
   - Whether it qualifies as a personal data breach under s.2(u)
   - Immediate containment and evidence-preservation steps
   - Whether DPBI intimation and Data Principal notice are likely required
   - Draft structure for DPBI initial intimation and Data Principal notice (without inventing facts)
   - Evidence to file (timestamps, logs, decision record, notices)

## Guardrail
Remind the user that Section 8(6) and Rule 7 commence on May 13, 2027, that this is readiness support, and that this is not legal advice.
