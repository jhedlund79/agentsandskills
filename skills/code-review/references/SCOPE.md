# PR Scope & Context

Understanding what a change is doing is the first step of code review.

## TL;DR

- PR should solve one problem; mixed concerns are harder to review
- Description should answer: what is this, why is it needed, how does it work?
- Scope should be right-sized: too small is easier to review, too large hides issues
- Linked issues provide context and requirements
- Branch naming helps understand intent at a glance
- Base understanding before reviewing details

## Understanding the Problem

Start by understanding what problem this solves:

### Read the PR Description
- What issue or problem does this address?
- Why is this change needed now?
- Are there design or API changes?
- Are there breaking changes?

### Check Linked Issues
- What are the requirements?
- What context is there on the problem?
- What constraints or decisions were already made?

### Understand the Scope
- How many files changed?
- Are changes in one logical area or multiple?
- Are there refactors mixed with new features?
- Is this a cleanup or a fix or a feature?

## Right-Sizing Changes

Reviewers can only absorb so much in one sitting:

### Good PR Size
- Solves one problem
- Changes in related areas (e.g., a feature + tests)
- Under 400 lines of code changes
- Takes 15-30 minutes to review thoroughly

### Large PRs Signal
- Multiple problems being solved at once
- Mixing refactors with features
- Unclear scope or intent
- Burnout risk for reviewers

If you see a large PR, ask: can this be split into smaller, logical pieces?
