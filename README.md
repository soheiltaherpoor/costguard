# CostGuard

Compare operating costs, usage scenarios and sustainable savings using explicit units, assumptions and evidence. English and Persian agent skill.

## Quick start

Place the repository in a directory named `costguard` under the skills directory supported by your agent. For a project using the `.agents/skills` layout, run from its root.

```sh
git clone https://github.com/soheiltaherpoor/costguard.git .agents/skills/costguard
```

Select the skill in your host or use its explicit invocation syntax.

```text
$costguard Compare self-hosted and managed storage costs at current load and twice the data volume.
```

Ask in English or Persian. For a Persian response with English deliverables, specify those choices in the request. Keep repository documentation in English. The skill works without a hosted service or other skills. Agent features and tool permissions depend on your host.

## Expected deliverables

| Step | Focus | Output |
| --- | --- | --- |
| 1 | Baseline | Cost ledger with source dates and unexplained differences |
| 2 | Allocation | Cost per service and unit of business activity |
| 3 | Scenarios | Comparable ranges with arithmetic and sensitivity assumptions |
| 4 | Savings | Ranked savings candidates and break-even ranges |
| 5 | Review | Tracking plan and decision triggers |

### Example decision

At 500 units, a fixed 100 plus 0.10 per unit costs 150. A flat 0.25 per unit costs 125 before migration or tax.

**Acceptance check** — Check the break-even near 667 units. If volume and billing windows differ, normalize before drawing conclusions.

Do not mix currencies, time windows or list and negotiated prices without an explicit conversion.

## Offline utility

Calculate costs in integer minor currency units for one period. Include taxes and discounts separately when relevant. Never mix billing windows or currencies.

Run from this repository with Python 3.10 or newer. Only the standard library is required. The helper reads one local file and prints JSON. It never invokes an agent, deploys changes or sends data over the network.

```sh
python3 -I scripts/check.py --self-test
python3 -I scripts/check.py --example
python3 -I scripts/check.py --input /path/to/input.json
```

Sample input

```json
{
  "units": 500,
  "options": [
    {
      "id": "fixed",
      "base_minor": 10000,
      "rate_minor": 10
    },
    {
      "id": "metered",
      "base_minor": 0,
      "rate_minor": 25
    }
  ]
}
```

Expected result

```json
{
  "totals_minor": {
    "fixed": 15000,
    "metered": 12500
  }
}
```

Use synthetic or redacted records. Keep input under 2 MB. Record collections support up to 2,000 entries. A successful exit means the utility computed a result. Inspect the result for gaps before making a decision.

## Verification and integration

1. Run the self-test and reproduce the example result.
2. Repeat the sample request in Persian. Check that the explanation follows the user's language, identifiers stay stable and unverified items are visible.
3. Remove a required evidence source. The agent should describe the limitation and continue independent work without inventing an outcome.

[Skill instructions](SKILL.md) · [Local utility](scripts/check.py)

Optional handoffs to [`$infrapilot`](https://github.com/soheiltaherpoor/infrapilot) · [`$ctocopilot`](https://github.com/soheiltaherpoor/ctocopilot). Integrations depend on the capabilities available in your host.

## Changelog

**1.0.0** — Initial release with bilingual agent instructions, domain workflow, worked example and offline checks.
