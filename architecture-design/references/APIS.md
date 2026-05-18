# API Design & Evolution

APIs are contracts; design them for evolution and graceful deprecation.

## TL;DR

- Design APIs for clients; consider how they will use and evolve with them
- Version APIs early; semantic versioning for clients to plan around
- Support deprecation paths; don't break clients without warning
- Use clear naming; API names should match the problem domain
- Document error cases; clients need to know what can fail
- Design for idempotency where possible; safe retries reduce complexity

## API Contracts

Clear contracts reduce surprise and make evolution possible:

### Document
- Request/response format (schema)
- Success and failure cases
- Error codes and messages
- Latency expectations
- Quotas or rate limits
- Required vs optional fields

### Version Strategy
- Major version for breaking changes
- Minor version for new features (backward-compatible)
- Patch version for fixes (no behavior changes)
- Support N-1 previous major versions during migration

### Deprecation Process
1. Announce deprecation with timeline (6-12 months)
2. Log warnings when deprecated APIs are used
3. Provide clear migration path and examples
4. Remove only after timeline expires and usage is zero
5. Document what changed and why

## Evolution Over Time

APIs evolve as understanding grows:

### Making Changes
- New fields are backward-compatible
- Renaming fields requires new fields, not removal
- Changing behavior requires new endpoint or version
- Removing fields must follow deprecation process

### Handling Misuse
- Document what clients should and shouldn't do
- Make common correct patterns easier than incorrect patterns
- Validate and reject invalid requests early
