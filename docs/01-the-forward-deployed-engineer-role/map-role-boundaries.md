# Map Role Boundaries

## Goal
Assign responsible and accountable roles for the five delivery activities without recording any approval that has not happened, and decide what to cut if delivery capacity halves while keeping the permission tests.

## Steps taken
1. Created the [role-boundaries table](../role-boundaries.md) for discovery, source approval, deployment, incident response and acceptance, marking every row approval pending.
2. Stated which duties stay with customer security and the operations lead.
3. Added a Tensions section naming the charter line the sponsor, legal and operations would each push against, and who decides.
4. Added a Capacity reduction section.
5. Studying alone, so used the request to halve capacity as a self-challenge, recorded under Results.

## Commands
~~~bash
git add .
git commit -m "01-the-forward-deployed-engineer-role: add role boundaries"
git push
git tag module-01
git push origin module-01
~~~

## Results
Artefact: [docs/role-boundaries.md](../role-boundaries.md)

**Challenge (self-challenge):** Delivery capacity halves. Which boundary gives?

**Response:** The scope boundary gives, not the permission boundary. I drop the customer records system and support-ticket sources and pilot with operations staff on the approved policy folders only. Permission and no-leak tests, citations and the abstain path stay, so the user still gets a current, approved, cited answer or an honest abstention. Customer security keeps source approval and the operations lead keeps production acceptance.

## Observations
Incident response was the hardest activity to split. The embedded FDE does the triage and often the fix, so it can feel like the FDE owns it. But the decision to pause or resume the release belongs to Halyard: the operations lead, and security for any access-control failure. Who is on call after the first release is still open and goes in the handover pack in module 07.
