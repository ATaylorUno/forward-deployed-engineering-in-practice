# Role boundaries: Ask Halyard

| Activity          | Responsible (does the work)                                                    | Accountable (approves)                                                                    | Status           |
| ----------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- | ---------------- |
| Discovery         | Embedded FDE, with a Halyard domain lead                                       | Halyard operations sponsor (scope)                                                        | Approval pending |
| Source approval   | Embedded engineer prepares the request                                         | Ops source owner; Halyard security approves access                                        | Approval pending |
| Deployment        | Embedded FDE builds and releases; Halyard platform team hosts                  | Halyard engineering lead                                                                  | Approval pending |
| Incident response | Embedded FDE triages during the first release                                  | Halyard operations lead; Halyard security for any access-control failure (release paused) | Approval pending |
| Acceptance        | QA lead runs the evidence gate (SME-reviewed questions, zero permission leaks) | Halyard operations lead (accepts production use)                                          | Approval pending |

Duties that stay with the customer: security approves every source and can pause the release on an access failure; the operations lead alone accepts production use. (assumption: role titles to confirm with the sponsor)

## Tensions

- **Sponsor (speed):** pushes against the charter's **Evidence gate** line, wanting to release before the SME-reviewed questions are complete. Decided by: Halyard operations lead, who accepts production use. (decision)
- **Legal (confidentiality):** pushes against the charter's **First users** line, because sales staff must never see legal documents, not even their titles. Decided by: Halyard security, which approves source access. (decision)
- **Operations (reliability):** pushes against the charter's **Outcome** line if success is measured only by speed, not by answers staying current and the service degrading safely. Decided by: Halyard operations lead. (decision)

## Capacity reduction

If delivery capacity halves, I stop the customer records system and support-ticket sources first and pilot with operations staff on the approved policy folders only. The user outcome stays: a current, approved, cited answer, or an honest abstention. Permission and no-leak tests, citations and the abstain path are not cut. (decision)
