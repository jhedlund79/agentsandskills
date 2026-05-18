# System Boundaries & Coupling

Well-defined boundaries reduce complexity and enable independence.

## TL;DR

- Design for responsibility, not layer; each component has a single clear job
- Minimize coupling across boundaries; tight coupling makes systems rigid
- Define clear contracts between components: inputs, outputs, failure modes
- Identify synchronous vs asynchronous boundaries based on failure tolerance
- Refactor when pain is clear; avoid premature decomposition
- Use interfaces as boundaries; they separate contract from implementation

## Identifying Boundaries

Effective boundaries follow responsibility:

### By Domain Responsibility
- Authentication: user identity and credential verification
- Authorization: access control decisions
- Payment: transaction processing and settlement
- Notification: event delivery to users
- Reporting: data aggregation and analysis

### By Failure Domain
- Internal service: failures affect local functionality only
- External service: failures require graceful degradation
- Data store: failures affect data availability
- Cache: failures are acceptable (data is retrievable)

## Minimizing Coupling

Coupling makes systems rigid and hard to change:

### Reduce Coupling By:
- Defining clear interfaces; consumers define what they need
- Versioning APIs early; support multiple versions during migration
- Using async messaging when failure domains are distinct
- Keeping data models separate; don't share internal representations
- Avoiding shared libraries for business logic; business rules should live where they're used

### Tight Coupling Smells:
- Changes to one component require changes elsewhere
- Circular dependencies between components
- Shared databases with multiple owners
- Hidden dependencies on internal implementation details
