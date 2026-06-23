# Access log summary

Analyze `/app/access.log` and write the result to `/app/report.json`.

## Success criteria

1. Create `/app/report.json`.
2. `/app/report.json` must contain a valid UTF-8 encoded JSON object.
3. The JSON object must use exactly these keys: `total_requests`, `unique_ips`,
   and `top_path`.
4. `total_requests` must equal the number of non-empty lines in `/app/access.log`,
   and `unique_ips` must equal the number of distinct client IP addresses, where
   the IP address is the first whitespace-delimited token on each line.
5. `top_path` must equal the most frequently requested HTTP path extracted from
   the quoted request portion of the log lines.
