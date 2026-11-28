# HubSpot Canary Health Report (PASS)

- **Checked At:** 2026-11-28T15:16:00.000Z
- **Canary Prefix:** `zzz_TEST_`
- **Canary Email:** `zzz_TEST_canary_1764342960000@example.invalid`
- **Contact ID:** `YOUR_SAMPLE_CONTACT_ID`
- **Observation Window:** 60s (poll interval: 10s)
- **Cleanup Enabled:** true

## Assertions
- **[PASS]** Property "hs_lead_status" matched expected value "ATTEMPTED_TO_CONTACT"
- **[PASS]** Property "lifecyclestage" matched expected value "lead"
- **[PASS]** Verified 1 associated task(s) matching "SLA" within 60s

## Cleanup Queue
- Queued 2 HubSpot delete action(s): tasks/YOUR_SAMPLE_TASK_ID, contacts/YOUR_SAMPLE_CONTACT_ID