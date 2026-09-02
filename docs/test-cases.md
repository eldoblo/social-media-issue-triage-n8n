# Test cases

These privacy-safe scenarios verify the workflow's three intended routes. They are hypothetical and do not describe a real employer, client, campaign, or incident.

## Test 1 — CRITICAL

**Input changes**

- `customer_impact`: `widespread`
- `legal_or_safety_flag`: `true`
- `media_interest`: `true`

**Expected result**

- `risk_level`: `CRITICAL`
- Owner includes crisis, legal, and senior-leadership review.
- `approval_required`: `true`
- Guidance pauses scheduled content and prepares a holding-statement draft for approval.

**Observed result:** Passed in n8n Cloud on 2 September 2026.

## Test 2 — HIGH

**Input changes**

- `customer_impact`: `multiple users`
- `legal_or_safety_flag`: `false`
- `media_interest`: `true`

**Expected result**

- `risk_level`: `HIGH`
- Owner is the communications lead.
- `approval_required`: `true`
- Guidance coordinates facts and prepares a response draft for approval.

**Observed result:** Passed in n8n Cloud on 2 September 2026.

## Test 3 — STANDARD

**Input changes**

- `customer_impact`: `single user`
- `legal_or_safety_flag`: `false`
- `media_interest`: `false`

**Expected result**

- `risk_level`: `STANDARD`
- Owner is the community or social lead.
- `approval_required`: `true`
- Guidance uses approved messaging and re-runs triage if conditions change.

**Observed result:** Passed in n8n Cloud on 2 September 2026.

## Regression checklist

After changing the workflow:

1. Run all three scenarios.
2. Confirm exactly one named risk path executes.
3. Confirm the original intake fields remain in the final packet.
4. Confirm `risk_level` and `rationale` agree.
5. Confirm every route includes an owner, timing target, guidance, and `approval_required: true`.
6. Confirm no outbound node has been added unintentionally.
