# Final project: Listing check v2.5 (hardened)

Review and harden your Listing check app: a threat model of every route, a real slip found by fuzzing and fixed at the root, no formula or HTML injection, security headers, a wrong-key lockout, privacy for strangers and 8 security checks in CI. 8 of 8 guardian-ready checks = Level 11 Guardian.

## Rubric
- project/THREATS.md (every route)
- tools/fuzz.js + tools/harden.js (the root fix)
- tools/inject.js + tools/sec_check.js (8 checks)
- app/secure.js: headers, lockout, privacy
- .github/workflows/security.yml + every test
- CHANGELOG v2.5, project/SECURITY_REPORT.md + SECURITY.md, Guardian-ready 8 of 8
