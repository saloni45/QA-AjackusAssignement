# TEST_OUTPUT

## Part 2 test run before fixes

Command:

```bash
$env:TEST_BASE_URL='http://localhost:3000'; npm test
```

Result summary:
- Test Files: 1 failed
- Tests: 2 failed, 1 passed

Failure details:
1. a viewer cannot update a task
- Expected: 403
- Received: 200
- Location: src/tests/part2.test.ts:57

2. a viewer cannot create a task
- Expected: 403
- Received: 401
- Location: src/tests/part2.test.ts:70

Sample output:

```text
FAIL  src/tests/part2.test.ts > task access control > a viewer cannot update a task
AssertionError: expected 200 to be 403

FAIL  src/tests/part2.test.ts > task access control > a viewer cannot create a task
AssertionError: expected 401 to be 403
```

## Part 2 test run after fixes

Command:

```bash
$env:TEST_BASE_URL='http://localhost:3000'; npm test
```

Result summary:
- Test Files: 1 passed
- Tests: 4 passed

Notes:
- Includes the original Part 2 access-control tests.
- Includes the added positive test: admin can update a task.

Sample output:

```text
✓ src/tests/part2.test.ts (4)
  ✓ task access control (4)
    ✓ a viewer cannot update a task
    ✓ a viewer cannot create a task
    ✓ a member can create a task
    ✓ an admin can update a task

Test Files  1 passed (1)
Tests       4 passed (4)
```
