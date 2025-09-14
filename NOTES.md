# NOTES — Ethics, Tips & Troubleshooting

## Ethics
- Only run password cracking on systems/data you own or have explicit written permission to test.
- Include a clear authorization statement in any public submission or report.

## Tips
- Use rules (-r) with wordlists to increase yield.
- Use masks for known password patterns (e.g., ?u?l?l?l?d?d).
- Monitor GPU temps; use --restore for long runs.

## Common errors
- "No such file or directory" => check wordlist path.
- Wrong hash type => confirm with `hashid` or similar tool.
- GPU drivers missing => install proper drivers and OpenCL.

