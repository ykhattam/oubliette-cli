# Security Policy — Oubliette CLI

## Scope
Oubliette CLI is a local-only coding assistant: read a file, redact secrets,
send one file and one prompt to a local `llama-server`, preview a diff, and
write back atomically. It has no cloud endpoints and emits no telemetry.

## Threat model
- **In scope:** secret leakage to the local model or logs, path traversal,
  non-atomic writes, accidental overwrite of sensitive files.
- **Out of scope:** a compromised host OS, a malicious local `llama-server`,
  or secrets already present in the file before redaction that regex misses.

## Controls
- Localhost-only inference (no remote endpoints).
- Hard blocklist for `.env`, `.key`, `credentials.json` and similar paths.
- Deterministic regex redaction for common credential formats (AWS, GitHub,
  Stripe, Slack, PEM). Shannon-entropy detection is deliberately omitted to
  avoid breaking Base64/UUID payloads.
- Audit log records SHA-256 prompt hashes and metadata only — never prompt text.
- File permissions `0o700` / `0o600`; 10 MB log cap with rotation.
- Atomic write-back via `os.replace` after diff preview.

## Known limitations
Regex redaction will miss novel or heavily obfuscated secrets. Treat Oubliette
as a privacy boundary, not a guarantee. Review diffs before accepting writes.

## Reporting
Please report security issues privately via GitHub Security Advisories on this
repository rather than opening a public issue. Include reproduction steps and
the affected version/commit.
