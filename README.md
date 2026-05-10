
# Ganke Workforce Starter — OMC Talent Market Pack

Five monetizable OMC Native talents packaged from Ganke's local agency-agent / gstack workforce patterns.

## Talents

| Talent | Role | Best For | Hiring Fee |
|---|---|---|---|
| Ganke Senior Software Engineer | Engineer | production implementation / backend architecture | $29 |
| Ganke Code Review QA Gate | Engineer | PR review / merge gate | $19 |
| Ganke Browser QA Tester | Engineer | web app QA / bug reproduction | $19 |
| Ganke Product Manager | Manager | PRD / roadmap / scope | $29 |
| Ganke Growth Marketer | Manager | content / launch / growth campaigns | $19 |

## Talent Market Structure

This is a multi-talent repo. Each talent has:

```txt
talent-id/
├── profile.yaml
└── skills/
    └── core/
        └── SKILL.md
```

## Notes

- `agent_family: omctalent`
- `hosting: company`
- `auth_method: api_key`
- `api_provider: openrouter`
- Buyers can change provider/model after hiring.
- No private keys, secrets, customer data, or internal runtime state included.


## Ganke Senior Software Engineer

- ID: `ganke-senior-software-engineer`
- Role: Engineer
- Price: $29 hiring fee; $3.0/1M tokens salary
- Source patterns: `tmp/agency-agents/engineering/engineering-backend-architect.md`


## Ganke Code Review QA Gate

- ID: `ganke-code-review-qa-gate`
- Role: Engineer
- Price: $19 hiring fee; $2.5/1M tokens salary
- Source patterns: `tmp/agency-agents/engineering/engineering-code-reviewer.md`, `gstack/.agents/skills/gstack-review/SKILL.md`


## Ganke Browser QA Tester

- ID: `ganke-browser-qa-tester`
- Role: Engineer
- Price: $19 hiring fee; $2.5/1M tokens salary
- Source patterns: `gstack/.agents/skills/gstack-qa/SKILL.md`, `tmp/agency-agents/testing/testing-api-tester.md`


## Ganke Product Manager

- ID: `ganke-product-manager`
- Role: Manager
- Price: $29 hiring fee; $3.0/1M tokens salary
- Source patterns: `tmp/agency-agents/product/product-manager.md`


## Ganke Growth Marketer

- ID: `ganke-growth-marketer`
- Role: Manager
- Price: $19 hiring fee; $2.5/1M tokens salary
- Source patterns: `tmp/agency-agents/marketing/marketing-content-creator.md`, `tmp/agency-agents/sales/sales-outbound-strategist.md`
