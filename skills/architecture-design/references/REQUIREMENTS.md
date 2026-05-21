# Requirements & Constraints

Understanding requirements is the foundation of good architecture.

## TL;DR

- Document scale requirements: current and projected data/traffic volumes
- Specify latency targets: acceptable response times for different operations
- Define consistency models: strong vs eventual consistency implications
- Identify failure tolerance: what can fail, what must not fail
- Map team constraints: skills, deployment patterns, operational capabilities
- Test assumptions: measure vs speculating about requirements

## Documenting Requirements

Good architecture starts with clear requirements:

### Functional Requirements
- What does the system do?
- Which operations are critical?
- What are the integration points?

### Non-Functional Requirements
- Scale: users, data volume, request rate
- Latency: acceptable response times
- Consistency: data freshness requirements
- Availability: uptime expectations and graceful degradation
- Security: data protection and access control

### Team & Operational Constraints
- How will this be deployed and operated?
- What monitoring and alerting is available?
- What are team members' expertise and constraints?
- How large can the architecture be to understand and maintain?

## Testing Assumptions

Requirements often come with implicit assumptions. Challenge them:

- Is the scale assumption correct? Are there peak vs average differences?
- Are the latency targets derived from user needs or just "fast"?
- Does consistency requirement match the actual business need?
- Can failures be tolerated or must everything work?

Measure current behavior and validate assumptions against reality.
