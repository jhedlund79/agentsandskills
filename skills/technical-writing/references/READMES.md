# READMEs: Clarity for New Users

A good README is the first thing users see. It should answer their questions quickly.

## TL;DR

- Start with a one-sentence description: what is this?
- Provide a quick-start: get people using it in 5 minutes
- Explain why it exists: what problem does it solve?
- Document common tasks: how do I use this?
- Include examples: show real, working code
- Link to detailed documentation: where do I learn more?

## README Structure

### Header
One sentence: what is this project?
```markdown
# MyProject

A lightweight, zero-config cache for distributed systems.
```

### Quick Start
Get users working in 5 minutes:
```markdown
## Installation

```bash
npm install myproject
```

## Quick Start

```javascript
const cache = new Cache();
cache.set('key', 'value');
console.log(cache.get('key')); // 'value'
```
```

### Why (Context & Motivation)
What problem does this solve? Why should someone use it?

```markdown
## Why MyProject?

- Zero configuration needed
- Works across servers
- Automatic expiration
```

### Features & Common Tasks
How do users accomplish common goals?

```markdown
## Basic Usage

### Setting values
...

### Retrieving values
...

### Expiration
...
```

### Contributing
How can people contribute?

### License
What license is this under?

## When to Update READMEs

- When you add a new feature
- When requirements change
- When examples become out of date
- When someone asks "how do I...?" — update the README
