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

- Infrastructure as code: version, test, review like source code.
- Immutable infrastructure: build once, deploy everywhere; no runtime drift.
- Blue-green and canary: reduce blast radius, fast rollback.
- Observability first: logs, metrics, traces, alerts baked in.
- Graceful shutdown: honor signals, drain connections, complete in-flight work.
- Health checks: liveness and readiness prevent broken services.
- Config management: environment variables or files; no secrets in code.
- Scaling policies: understand when to scale; auto-scaling hides problems.
- On-call clarity: runbooks, alerts, dashboards help operators respond.
- Automate toil: standardize deployments, reduce repetitive work.

## Workflow

1. **Plan for production**: Partial failures, unreliable networks, eventual consistency.
2. **Design pipelines**: Automated build/test/package/deploy, IaC, progressive deployment.
3. **Build observability**: Structured logs, metrics, distributed tracing, smart alerts.
4. **Test failures**: Document scenarios, test detection/response, practice runbooks.
5. **Configure safely**: Environment variables or files, secrets vault, no code secrets.
6. **Monitor and respond**: Dashboards, alerting, on-call procedures, incident response.

5. **Manage configuration and secrets.**
   - Store config in environment variables or files
   - Keep secrets separate from code
   - Use secrets management tools in production
   - Rotate credentials regularly

## Model Selection

- **Claude**: Complex failure scenarios, disaster recovery design, multi-region strategies, incident response.
- **GPT-5 mini**: Config template generation, health check syntax, alerting rule formatting, runbook steps.

## Agent Handoffs

This skill can hand off to:
- **architecture-design**: For infrastructure architecture and scaling strategy.
- **technical-writing**: For documentation, runbooks, and incident procedures.
- **go-style-guide**: For Go service deployment and graceful shutdown patterns.

---

## Reference Materials

- DEPLOYMENT, INFRASTRUCTURE, SCALING, CONFIGURATION
- SECRETS, LOGGING, METRICS, TRACING, HEALTH-CHECKS
- ALERTING, RUNBOOKS, INCIDENT-RESPONSE
