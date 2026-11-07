# Agent Run Limits

## Status

Done

## Goal

Bound each Main, Task, and interaction-worker execution with a role-appropriate model-step ceiling so a runaway run cannot consume memory indefinitely.

## Current Behavior

- Main, Task, and interaction workers use host-owned ceilings of 10, 60, and 250 model steps.
- Worker delegation reapplies the 250-step ceiling independently of model-supplied options.

## Milestones

### 1. Enforce Role Limits

Implementation tasks:

- Define one host-owned step limit for each agent role.
- Apply the worker limit at both its default options and delegation boundary.
- Keep the limits out of model-facing tool parameters.

Exit criteria:

- Main stops after 10 model steps, Task after 60, and interaction workers after 250.
- Worker delegation cannot raise or remove the 250-step ceiling.

### 2. Validate and Document

Implementation tasks:

- Add focused regression assertions for all three role limits and the delegation override.
- Update the backend architecture to describe the enforced limits.

Exit criteria:

- Targeted tests, build, and lint pass.
- Architecture documentation reflects current runtime behavior.

## Tests

- Assert Main and Task default/runtime options use their respective limits.
- Assert worker defaults and delegation both use the worker limit.

## Validation Commands

```bash
cd backend
npm run build
TEST_DATABASE_URL=postgresql://pal:pal@127.0.0.1:15433/pal_test npx vitest run test/task-agents.spec.ts test/task-workers.spec.ts
npm run lint
```

## Validation

- Backend build passes.
- The focused Main, Task, worker-default, and delegation-cap regressions pass: 3/3.
- Type-aware lint and adapter-boundary checks pass.
- The full backend suite passes 110/111 tests. The unrelated `main-session.spec.ts` provider-spy assertion still expects the older three-argument `chatgptModel` call and does not account for the existing telemetry options argument.

## Overall Exit Criteria

- Every agent execution has the requested role-specific ceiling.
- Existing task and worker lifecycle behavior remains unchanged below the ceiling.
