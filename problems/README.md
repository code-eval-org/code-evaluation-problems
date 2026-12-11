# Problems

One folder per problem. Each folder contains:

| File | Content | Visibility |
|---|---|---|
| `metadata.json` | `id`, `title`, `difficulty`, `time_limit_ms`, `memory_limit_mb`, `output_mode` | public fields |
| `statement.md` | Problem statement shown by the API and the frontend | public |
| `sample.json` | Example test cases, `is_hidden: false` | public |
| `hidden.json` | Grading test cases, `is_hidden: true` | **private** |

## Difficulty

Every problem has a `difficulty` in `metadata.json`. Allowed values:

| Value | Meaning |
|---|---|
| `easy` | Direct input/output or a single simple operation |
| `medium` | Needs a basic algorithm or data structure (loops, stacks, sorting, DP) |
| `hard` | Needs a non-trivial algorithm (backtracking, graph search, dynamic programming) |

## Test case format

Both JSON files hold an array of test cases:

```json
{
  "id": "00000000-0000-0000-0001-000000000001",
  "stdin": "2\n",
  "expected_stdout": "4\n",
  "is_hidden": false
}
```

## Stable IDs

Seeding is idempotent because every problem and every test case has a fixed UUID.

- Problem ids look like `00000000-0000-0000-0000-0000000000NN`, where `NN` is the
  zero-padded problem number.
- Test case ids look like `00000000-0000-0000-PPPP-000000000NNN`, where `PPPP` is the
  zero-padded 4-digit problem number, `001`-`099` are sample tests and `101`-`199` are
  hidden tests.

Never change the `id` of a test case that exists in a deployed database, and never reuse one.
To change a test, edit its content and keep the id. To add a test, use the next free number.

## Rules

- `hidden.json` must never be copied into the API, worker or frontend images, and this
  repository must stay private.
- `expected_stdout` ends with a newline. Comparison is controlled by `output_mode`
  (`normalized` ignores trailing whitespace, `exact` does not).