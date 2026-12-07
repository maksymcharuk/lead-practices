---
name: delivery-incident-postmortem
description: Incident management and blameless postmortems - severity levels, roles (incident commander, comms, ops), first response (mitigate before root cause), communication cadence, rollback decision, timeline, contributing factors, and action items. Use during or after a production incident, outage or bad release, when writing a postmortem, or when setting up an on-call/incident process.
---

# Incidents and postmortems

## During an incident
1. **Declare** early; set severity (SEV1 = key journey down for many users / data or money at risk; SEV2 = degraded or subset; SEV3 = minor).
2. **Assign roles**: Incident Commander (decides, coordinates — not debugging), Ops/Tech lead (investigates), Comms (stakeholders and status page), Scribe (timeline).
3. **Mitigate first, diagnose later**: roll back the last deploy, flip the flag off, fail over, scale up, block a bad client. Ask "what changed?" (deploys, config, flags, dependencies, traffic).
4. **Communicate** on a fixed cadence (e.g. every 30 min for SEV1): impact, what we're doing, next update time. Plain language, no blame.
5. **Resolve**: confirm via metrics that users are fine, not just that the fix deployed. Keep watching for an hour.

## Postmortem (within 5 working days for SEV1/2)
Template:
- **Summary**: what happened, impact in numbers (users affected, duration, revenue/requests lost), severity.
- **Timeline** (UTC + local): detection, escalation, key decisions, mitigation, resolution. Note time-to-detect and time-to-mitigate.
- **Contributing factors**: technical and process; use "5 whys" or a causal tree. There is rarely one root cause.
- **What went well / what was hard / where we got lucky.**
- **Action items**: specific, owned, dated, prioritised; mix of prevent, detect faster, mitigate faster. Track them like product work.

## Blameless rules
- [ ] Focus on systems and conditions, not people. "The deploy pipeline allowed X" instead of "Y forgot".
- [ ] Assume everyone acted reasonably with the information they had.
- [ ] Share the postmortem widely; review action-item completion monthly.

## Prepare in advance
- [ ] Runbooks for top failure modes; on-call rota with handover; one-command rollback; status page; contact list for third parties; game days to rehearse.
