# Scope and Rules of Engagement

## Program context

The source assessment identifies the Vanguard Vulnerability Disclosure Program on HackerOne as the program context and `*.vanguard.com` as the primary domain pattern reviewed in the report.

## Scope discipline

The source report notes that linked subdomains require individual scope verification and that third-party assets must not be tested without authorization. Therefore, hostname discovery is treated as reconnaissance data—not as blanket permission to test every discovered host.

## Safety boundaries recorded

- No authentication bypass was attempted.
- No sensitive user data was accessed.
- No destructive or disruptive testing was performed.
- No production exploitation was performed.
- Automated testing restrictions and program-specific rules must be checked before any future testing.

## Assessment objective

Document publicly observable attack-surface information, organize a test plan, and distinguish completed passive/offline review from testing that was not performed.

## Authorization note

The source report records authorization review as pending in its assessment-planning section. This repository therefore does not describe the work as a completed active penetration test. Any future active testing requires fresh confirmation of program scope, authorization, and permitted methods.
