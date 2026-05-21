# Deployment Strategies

Safe deployment strategies reduce risk and enable quick rollback.

## TL;DR

- Automate deployments; manual deployments are error-prone
- Use progressive deployments (blue-green, canary); roll out safely
- Implement rollback procedures; be able to revert quickly
- Test deployments; make sure the deploy process works
- Monitor during rollout; catch issues early
- Keep deployments small and frequent

## Blue-Green Deployments

Two identical environments; traffic switches between them.

### How It Works
1. Deploy new version to "green" environment (idle)
2. Smoke test the green environment
3. Switch traffic from blue to green
4. Keep blue running for quick rollback
5. After monitoring period, retire blue or use for next version

### Advantages
- Instant rollback: flip traffic back to blue
- Test before production: green environment is production-like
- Zero downtime: traffic switches instantly

### Disadvantages
- Double infrastructure cost during rollout
- Database migrations are complex
- Statefulness breaks the model

## Canary Deployments

Roll out gradually to a small percentage of traffic; increase if healthy.

### How It Works
1. Deploy new version to a subset of servers (5% traffic)
2. Monitor metrics and errors
3. If healthy, increase to 25%, then 50%, then 100%
4. If issues, rollback to old version

### Advantages
- Catch issues before affecting all users
- Gradual rollout reduces risk
- Easy rollback if issues detected

### Disadvantages
- More complex to set up
- Multiple versions running simultaneously (complexity)
- Requires good metrics and alerting

## Rollback Procedures

Always know how to revert:

### What to Test
- Can I roll back automatically?
- Can I roll back manually?
- What's the rollback time?
- Can I handle in-flight requests?

### Graceful Shutdown
- Accept no new requests
- Allow in-flight requests to complete
- Close connections cleanly
- Log shutdown for debugging
