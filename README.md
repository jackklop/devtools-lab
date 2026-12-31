# API Health Checker

**Did the endpoint respond, and how long did it take?**

This Python tool reads a list of URLs, sends a GET request to each one, and writes the results to a JSON file. It keeps going if an endpoint times out.

## Run a check

From the repository root, use Python 3 with a virtual environment.

```sh
cd projects/2026-04-02-api-health-checker
python -m pip install -r requirements.txt
python main.py
```

The included [configuration](projects/2026-04-02-api-health-checker/config.json) checks three public endpoints with a five-second timeout. Edit the URLs to run the same check against your own services.

## Read the results

In this [saved example](projects/2026-04-02-api-health-checker/results.json), the third endpoint returned a 503 even though its path ends in `/200`. The checker uses the actual response code to decide whether a request passed.

```text
PASS | https://api.github.com | status=200 | latency=83.22 ms
PASS | https://jsonplaceholder.typicode.com/posts | status=200 | latency=57.77 ms
FAIL | https://httpbin.org/status/200 | status=503 | error=None
Summary: 2/3 checks passed
```

An HTTP error still has a response. A connection failure or timeout leaves the status and latency empty and includes an error message.

[View the implementation](projects/2026-04-02-api-health-checker/main.py) · [Configuration and output reference](projects/2026-04-02-api-health-checker/README.md)
