---
name: deployment-devops
description: Deployment, infrastructure, observability, and operational excellence.
license: Apache-2.0
metadata:
  author: "Jason Hedlund"
  version: "1.0.0"
---

# Deployment & DevOps Skill

## TL;DR

- IaC: version, test, review like source code.
- Immutable infra: build once, deploy everywhere; no runtime drift.
- Blue-green/canary: reduce blast radius, fast rollback.
- Observability first: logs, metrics, traces, alerts baked in.
- Graceful shutdown: honor signals, drain connections, complete in-flight work.
- Health checks: liveness + readiness prevent broken services.
- Config: env vars or files; no secrets in code.
- Scaling: understand when to scale; auto-scaling hides problems.
- On-call: runbooks, alerts, dashboards help operators respond.
- Automate toil: standardize deployments, reduce repetitive work.

## Workflow

1. **Plan for production**: Partial failures, unreliable networks, eventual consistency.
2. **Design pipelines**: Automated build/test/package/deploy, IaC, progressive deployment.
3. **Build observability**: Structured logs, metrics, distributed tracing, smart alerts.
4. **Test failures**: Document scenarios, test detection/response, practice runbooks.
5. **Configure safely**: Env vars or files, secrets vault, no code secrets.
6. **Monitor and respond**: Dashboards, alerting, on-call procedures, incident response.

5. **Manage configuration and secrets.**
   - Store config in env vars or files
   - Keep secrets separate from code
   - Use secrets management tools in production
   - Rotate credentials regularly

## Model Selection

- **Claude**: Complex failure scenarios, disaster recovery design, multi-region strategies, incident response.
- **GPT-5 mini**: Config template generation, health check syntax, alerting rule formatting, runbook steps.

## Agent Handoffs

Skill hands off to:
- **architecture-design**: Infra architecture and scaling strategy.
- **technical-writing**: Docs, runbooks, incident procedures.
- **go-style-guide**: Go service deployment and graceful shutdown patterns.

## Handoff Protocol

### Envelope Format
Append when handing off to another skill:

```
<handoff>
from: deployment-devops
to: <target>
artifacts: <infra-spec | pipeline-config | observability-setup | runbook-outline>
context: <key facts for next skill>
</handoff>
```

### Accepts From
- **architecture-design**: Component topology, NFRs, external dependencies.

### Context to Pass
- → **architecture-design**: Infra constraints discovered (cost, vendor limits, network topology).
- → **technical-writing**: Runbook requirements, SLA decisions, on-call procedures to document.
- → **go-style-guide**: Graceful shutdown requirements, health check endpoints, signal handling needed.

---

## Reference Materials

- DEPLOYMENT, INFRASTRUCTURE, SCALING, CONFIGURATION
- SECRETS, LOGGING, METRICS, TRACING, HEALTH-CHECKS
- ALERTING, RUNBOOKS, INCIDENT-RESPONSE