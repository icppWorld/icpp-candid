# Security policy

## Reporting a vulnerability

Report it privately: on this repository's
[Security page](https://github.com/icppWorld/icpp-candid/security), click
"Report a vulnerability". Please do not open a public issue or pull request
for it.

Describe the affected version, how to reproduce it, and what an attacker gains.
You are credited in the published advisory, unless you prefer not to be.

## Supported versions

Fixes go into the next release, on top of the latest one. Older releases get no
fixes.

A canister contains the C++ code of the icpp-candid version that built it. To get
a fix into a deployed canister, install the fixed icpp-pro, which has the same
version number, then rebuild and upgrade the canister.

## What counts

- A flaw in this library that lets someone do what they should not, such as a
  Candid message that corrupts memory when it is decoded.
- For a flaw in the rest of icpp-pro, report to
  [icpp-pro](https://github.com/icppWorld/icpp-pro/security). When in doubt,
  report it here.

Confirmed vulnerabilities in a released version are published as
[security advisories](https://github.com/icppWorld/icpp-candid/security/advisories), with a
CVE.
