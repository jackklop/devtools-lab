# API Health Checker

[Quick start](../../README.md#run-a-check) · [Source](main.py) · [Example report](results.json)

## Configuration

Edit [config.json](config.json) in this directory. Run `python main.py` here so the checker can find the file.

```json
{
  "urls": ["https://api.github.com", "https://example.com/"],
  "timeout_seconds": 5
}
```

- **`urls`** lists the endpoints to check in order. Each URL gets one GET request.
- **`timeout_seconds`** defaults to five seconds. It controls how long Requests waits to connect or receive data.

## Output

Each run prints a summary and replaces `results.json` with an array of results.

| Field | Meaning |
| --- | --- |
| `url` | Original URL from the configuration |
| `status` | HTTP response code, or `null` if the request failed before a response |
| `latency_ms` | Elapsed time in milliseconds, or `null` on a request exception |
| `success` | `true` when the final HTTP status is 200 through 399 |
| `error` | Request exception message, or `null` when a response arrived |

A failed check appears in the report but does not by itself change the process exit code. For automation, read the `success` field for each result.

## Progress Log

These entries come from the [project automation](../../scripts/daily_improve.py). They record task names, including ideas that have yet to be implemented. The reference above describes the current program.

- 2026-04-02: Add config file support
- 2026-04-02: Add JSON output
- 2026-04-03: Add retry logic
- 2026-04-04: Add CLI arguments
- 2026-04-06: Add logging to file
- 2026-04-07: Improve README with architecture section
- 2026-04-14: Add CSV export
- 2026-04-15: Add environment variable support
- 2026-04-18: Add simple tests
- 2026-04-30: Refactor health check logic into functions
- 2026-05-02: Add status summary by endpoint
- 2026-05-03: Add timeout config
- 2026-05-11: Add custom headers support
- 2026-05-13: Add user agent support
- 2026-05-16: Add basic concurrency
- 2026-06-09: Add sample config file
- 2026-07-21: Add output formatting cleanup

- 2027-01-01: Improve README examples