# Launch PM — Reusable Agent Template

Agentic Project Manager system with auditor sub-agents. Manages product launches through a state machine with human gates, delegating to builders and auditing with opposing-incentive reviewers.

## Setup for a new project

1. Copy agent definitions into your project:
   ```bash
   mkdir -p .claude/agents
   cp launch-pm.md .claude/agents/
   cp gap-probe.md .claude/agents/
   cp puncture-probe.md .claude/agents/
   ```

2. Create the launch directory scaffold:
   ```bash
   mkdir -p launch/checklists
   ```

3. Create `launch/state.yaml` (starting state):
   ```yaml
   current_phase: 1
   current_state: planning
   phases:
     1: { name: "Foundation", states: [planning, brand, constraints] }
     2: { name: "Build", states: [content, design, technical] }
     3: { name: "Pre-launch", states: [qa, compliance, staging] }
     4: { name: "Launch", states: [soft-launch, public-launch] }
     5: { name: "Post-launch", states: [monitoring, iteration] }
   audit_trail: []
   ```

4. Create `launch/constraints.yaml` with your project's hard rules:
   ```yaml
   # Example:
   regulatory:
     - "Must include terms of service link"
     - "No misleading claims about pricing"
   brand:
     - "Use approved color palette only"
     - "Logo must appear on every public page"
   ```

5. Copy and customize `boundaries.yaml` into `launch/`:
   ```bash
   cp boundaries.yaml launch/
   ```

6. Replace `{{PROJECT_NAME}}` in `launch-pm.md` with your project name.

7. (Optional) Create `launch/memory.yaml` as empty list: `[]`

## Running

```bash
# As a dedicated agent session
claude --agent launch-pm

# Or invoke from main session
# @launch-pm
```

## What's included

| File | Purpose |
|------|---------|
| `launch-pm.md` | PM agent — manages state, delegates, reports |
| `gap-probe.md` | Pre-creation blind spot detector |
| `puncture-probe.md` | Post-creation epistemic grounding auditor |
| `boundaries.yaml` | Default autonomy boundaries template |

## Customization points

- **Phases/states** in `state.yaml` — adapt to your launch stages
- **Constraints** in `constraints.yaml` — your industry/project rules
- **Boundaries** in `boundaries.yaml` — what the PM can do autonomously
- **Builder agents** — the PM delegates to your existing global agents; add/remove from the list in `launch-pm.md`
- **Skills** — add or remove skill references based on what you have installed
