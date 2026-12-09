# Write the Engagement Charter

## Goal
Write a one-page charter for Ask Halyard that states the user outcome, what is excluded and who decides, and record a sponsor objection whose reply keeps the permission gate.

## Steps taken
1. Created the course repository with a README, `.gitignore` and [evidence template](../evidence-template.md).
2. Created the [engagement charter](../engagement-charter.md) from the module starter.
3. Rewrote the Outcome (measured by timed sample lookups and counted interruptions to colleagues, baseline and target to agree with the sponsor), Not in scope (read-only first release) and Decision rights (adds the operations lead accepting production use) lines.
4. Labelled every line `(assumption)` or `(approval pending)`.
5. Wrote a sponsor objection and reply, recorded under Results.

## Commands
~~~bash
git add .
git commit -m "01-the-forward-deployed-engineer-role: add engagement charter"
git push
~~~

## Results
Artefact: [docs/engagement-charter.md](../engagement-charter.md)

**Sponsor objection:** "Just let the first release search all documents so it's useful straight away."

**FDE reply:** I agree the first release needs to be useful quickly, but I can't drop the permission checks: sales staff must never see legal documents, not even their titles. Instead, we pilot with a small group of sales and operations staff on a smaller set of approved documents, and add each further source once it passes the permission checks and customer security has approved access to it. That gets something useful in front of users quickly without lowering the security standard.

## Observations
The line I am least sure of is **Open assumption: current policies have a named authoritative owner**. If policies have no clear owner, "current and approved" cannot be proven for any answer. The Halyard operations sponsor could confirm it, with each source owner confirming their own documents.
