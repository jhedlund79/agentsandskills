# Unit Testing Best Practices

Unit tests form the foundation of test suites and provide fast feedback.

## TL;DR

- Unit tests should be fast, isolated, and deterministic
- Test one concern per test; multiple assertions are okay if they test the same behavior
- Use descriptive names; `TestUserCannotLoginWithInvalidPassword()` > `TestLogin()`
- Arrange-act-assert pattern: setup, execute, verify
- Avoid test interdependencies; each test should stand alone
- Mock external dependencies; test real interactions with collaborators

## Test Structure

Clear structure makes tests maintainable:

### Arrange-Act-Assert
```
// Arrange: Setup test conditions
user := NewUser("alice@example.com")

// Act: Execute the behavior being tested
err := user.Login("wrong-password")

// Assert: Verify the result
if err == nil {
    t.Errorf("expected error for invalid password")
}
```

### Test Names
- Describe the scenario: what is being tested and conditions
- Explain expected outcome: what should happen
- Examples:
  - `TestLoginFailsWithInvalidPassword`
  - `TestCacheEvictsOldestWhenFull`
  - `TestParseRejectsEmptyInput`

## Isolation & Independence

Tests should be isolated for reliability:

### Avoid Shared State
- Don't reuse data between tests
- Don't run setup once for all tests; setup for each
- Tests should pass in any order

### Mock External Dependencies
- Databases, APIs, filesystems
- Real integration tests should be separate
- Mocks make tests fast and deterministic

## Edge Cases & Error Handling

Good tests catch real bugs:

### Test Error Paths
- Invalid input
- Missing required fields
- Type mismatches
- Boundary conditions

### Test Edge Cases
- Empty inputs (zero, empty string, empty list)
- Maximum sizes
- Negative numbers
- Concurrent access
