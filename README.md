# Social Media Issue Triage & Escalation — n8n Starter Kit

A credentials-free n8n workflow that helps marketing and communications teams classify a reported social-media issue, route it to an appropriate owner, and assemble a structured packet for human review.

The workflow is deliberately a **drafting and decision-support tool**. It does not monitor social networks, contact stakeholders, or publish a response.

## The problem

When an issue begins developing online, teams often lose time answering basic process questions:

- Is this routine community management or a wider reputation risk?
- Which observable signal changes the escalation level?
- Who owns the next assessment?
- What must be reviewed before anyone responds?

This starter kit makes those decisions visible without pretending that a generic template can replace an organisation's approved policy.

## Practical perspective

Automation is most useful here when it reduces ambiguity, not when it removes judgment. The workflow automates classification and routing while keeping the consequential decision—whether and how to communicate—with a person.

Three design choices matter:

1. **Observable triggers:** legal or safety flags, customer impact, and media interest determine the route.
2. **Explicit ownership:** every route assigns an assessment owner and example response target.
3. **Human control:** every output sets `approval_required` to `true` and stops before external communication.

## Workflow

![n8n workflow overview showing intake, risk assessment, three escalation paths, and human review output](assets/workflow-overview.png)

```mermaid
flowchart LR
    A["Manual trigger"] --> B["Hypothetical issue intake"]
    B --> C["Assess risk"]
    C --> D{"Route by risk level"}
    D -->|CRITICAL| E["Crisis, legal and leadership review"]
    D -->|HIGH| F["Communications lead review"]
    D -->|STANDARD| G["Community or social lead review"]
    E --> H["Human review packet"]
    F --> H
    G --> H
```

### Classification logic

| Level | Example trigger | Suggested owner | Example timing |
|---|---|---|---|
| CRITICAL | Legal/safety flag, or widespread customer impact | Crisis lead with legal and senior leadership | Immediate assessment |
| HIGH | Media interest, or multiple users affected | Communications lead | Assess within 30 minutes |
| STANDARD | None of the above | Community or social lead | Assess within four business hours |

These are demonstration defaults—not legal advice, service-level commitments, or official policy.

## What's included

- [`workflow/social-media-issue-triage.json`](workflow/social-media-issue-triage.json) — importable n8n workflow.
- [`docs/test-cases.md`](docs/test-cases.md) — three hypothetical scenarios and verified routes.
- [`LINKEDIN_POST.md`](LINKEDIN_POST.md) — proposed launch post.
- [`LICENSE`](LICENSE) — MIT License.

## Import and run

1. Download `workflow/social-media-issue-triage.json`.
2. In n8n, open a project and choose **Import from File**.
3. Review every sticky note and replace the sample owners, triggers, and timing targets with approved internal policy.
4. Open **Example Issue Intake** and enter hypothetical or privacy-safe test data.
5. Select **Execute workflow**.
6. Inspect **Human Review Packet** to confirm the risk level, rationale, owner, timing, approval flag, and response guidance.

No credentials or external services are required.

## Input fields

| Field | Type | Purpose |
|---|---|---|
| `issue_summary` | String | Brief, privacy-safe description of the issue |
| `channel` | String | Channel where the issue was observed |
| `market` | String | Relevant market or operating area |
| `severity_signals` | String | Observable signals supporting assessment |
| `customer_impact` | String | `single user`, `multiple users`, or `widespread` |
| `legal_or_safety_flag` | Boolean | Whether specialist legal/safety review may be needed |
| `media_interest` | Boolean | Whether credible media interest is present |
| `reported_at` | String | Reporting timestamp |

## Safe adaptation checklist

- Replace example owners with approved roles, not personal names.
- Replace timing examples with formally agreed targets.
- Validate escalation triggers with communications, legal, security, customer care, and leadership as applicable.
- Do not enter personal customer data, credentials, confidential incidents, or unpublished response language.
- Add outbound integrations only after access controls, approval gates, logging, and failure handling have been reviewed.
- Keep the workflow inactive while testing.

## Verification

Tested manually in n8n Cloud on 2 September 2026 using hypothetical data:

- CRITICAL route: passed.
- HIGH route: passed.
- STANDARD route: passed.
- All three routes reached `Human Review Packet` with `approval_required: true`.
- Credential scan: no credential references found in the exported JSON.
- External-action scan: no email, messaging, social-media, webhook, or API nodes are present.

See [`docs/test-cases.md`](docs/test-cases.md) for the scenarios and expected outputs.

## Repository structure

```text
social-media-issue-triage-n8n/
├── README.md
├── LINKEDIN_POST.md
├── workflow/
│   └── social-media-issue-triage.json
├── docs/
│   └── test-cases.md
├── assets/
│   └── workflow-overview.png
└── LICENSE
```

## Sources and further reading

The implementation references official n8n documentation. The workflow logic and communications framing in this repository are original to this starter kit.

- [n8n documentation](https://docs.n8n.io/)
- [Code node cookbook](https://docs.n8n.io/code/cookbook/code-node/)
- [Referencing data in the n8n UI](https://docs.n8n.io/data/data-mapping/data-mapping-ui/)
- [Workflow sharing and credential considerations](https://docs.n8n.io/workflows/sharing/)
- [n8n source-control guidance](https://docs.n8n.io/source-control-environments/create-environments/)

Sources last checked: 2 September 2026.

## Privacy and disclosure

All examples are hypothetical. This resource contains no employer process, client information, personal customer data, credentials, or claimed campaign results. It is a neutral starting point and must be adapted to applicable policies, laws, platform terms, and risk tolerances.

## License

Released under the [MIT License](LICENSE).

## Maintainer

Ahmed Abdelghani — Director of Marketing, Public Relations and Social Media at Virgin Mobile. GitHub: [`@eldoblo`](https://github.com/eldoblo).
