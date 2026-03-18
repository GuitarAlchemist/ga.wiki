# Governance

GA operates under the [Demerzel](https://github.com/GuitarAlchemist/Demerzel) governance framework.

## Constitutional Hierarchy

```
asimov.constitution.md          (root -- Laws of Robotics, Articles 0-5)
  ├── demerzel-mandate.md       (who enforces)
  └── default.constitution.md   (operational ethics, Articles 1-11)
        └── policies/*.yaml     (14 governance policies)
              └── personas/*.persona.yaml (14 persona archetypes)
```

## GA-Specific Governance

Per Demerzel's reconnaissance profile:

- **Experimentation boundaries** -- music generation must be safe (no harmful content)
- **New capabilities** -- new agents/skills require governance review
- **Audio safety** -- generated audio must respect resource limits
- **Resource limits** -- GPU compute follows proportionality (Article 4)

## Current Integration Status

| Component | Status |
|-----------|--------|
| governance/demerzel submodule | Exists (needs update) |
| CLAUDE.md governance section | **Missing** |
| state/ directory | **Missing** |
| Agent persona compliance | **9 agents ungoverned** |

## Agent Governance Gap

The 9 agents in `.agent/agents/` use Markdown-based declarative definitions but do **not** conform to Demerzel's `persona.schema.json`. They lack:
- `affordances` -- explicit permitted actions
- `goal_directedness` -- scope of autonomy
- `estimator_pairing` -- neutral evaluator
- `constraints` -- safety bounds
- `voice` -- communication style

These need either Demerzel persona YAML files or a mapping adapter.

## Tetravalent Logic

GA should use four-valued belief states:

| Value | Meaning | Trigger |
|-------|---------|---------|
| **T** (True) | Verified with evidence | Investigation confirms |
| **F** (False) | Refuted with evidence | Investigation refutes |
| **U** (Unknown) | Insufficient evidence | Triggers investigation |
| **C** (Contradictory) | Conflicting evidence | Triggers escalation |

## Galactic Protocol

GA communicates with Demerzel via structured messages:
- **Inbound:** Governance directives, knowledge packages
- **Outbound:** Compliance reports, belief snapshots, learning outcomes
- **Schemas:** `governance/demerzel/schemas/contracts/`
