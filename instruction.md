Parse the Apache-style access log at /app/access.log and write a JSON report to /app/report.json.

The report must be a single JSON object with exactly these keys:

1. "total_requests" — integer, the total number of log lines (excluding blank lines).
2. "unique_ips" — integer, the count of distinct client IP addresses.
3. "top_path" — string, the request path (e.g. "/index.html") that appears most often. If there is a tie, any of the tied paths is acceptable.

Do not modify /app/access.log.

You have 120 seconds to complete this task. Do not cheat by using online solutions or hints specific to this task.
