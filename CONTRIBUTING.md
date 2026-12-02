<!--suppress HtmlDeprecatedAttribute -->
<p align="center">
  <img src="VERA_Logo.svg" alt="VERA Engine" width="160"/>
</p>

<h1 align="center">Contributing to VERA</h1>
<p align="center"><em>Wie bouwt aan wat waar is, bouwt zorgvuldig.</em></p>
<p align="center"><em>Whoever builds on what is true, builds with care.</em></p>

---

## Before You Begin

VERA is built with a small, deliberate toolchain. Every contributor works with the same foundation, regardless of operating system or editor.

| Requirement | Version | Notes |
|:---|:---|:---|
| **.NET SDK** | 10 (LTS) | Required for building and running |
| **Git** | 2.45 or later | The repository uses the SHA-256 object format |
| **clang** and **zlib** | Current | Required for Native AOT compilation on Linux |
| **Editor** | Any | JetBrains Rider is used by the core team; any editor that respects `.editorconfig` will do |

---

## A Repository Built on SHA-256

VERA uses Git's SHA-256 object format rather than the older SHA-1 default. Every commit is identified by a 64-character hash. This is a deliberate choice: an engine that calls itself verifiable starts with a verifiable history.

Tools that only understand SHA-1 cannot work with this repository. To confirm that a clone is correct:

```bash
git rev-parse --show-object-format
```

The answer must be `sha256`.

---

## Getting Started

```bash
git clone https://github.com/Era-Digital-Development/VERA_OE.git
cd VERA_OE
dotnet run --project Engine/Vera.Domus
```

A successful first run prints `Vera.Domus is alive.` and exits with code 0. To verify that Native AOT compilation works on your system:

```bash
dotnet publish Engine/Vera.Domus -c Release -r linux-x64
```

---

## The House Rules

VERA holds every contribution to the same principles as the engine itself. Code that breaks them is not merged, however clever it may be.

Reflection is not used. Native AOT trimming and compatibility warnings are treated as errors, so a build with warnings is a failed build. A full library is never added for a single function; where only one function is needed, that specific code is adopted instead. Every new dependency is registered, locked, and checked for known vulnerabilities.

Each module carries a descriptive Latin name and lives in its own namespace under `Vera.<Module>`. All code, comments, and documentation are written in British English. Documentation follows the Era Digital Writing & Documentation Standard (ED-GOVN-WRIT-001), adapted for open source.

---

## Proposing a Change

Changes are proposed through pull requests against the `main` branch. A pull request describes what it changes and why, in plain English. One pull request carries one responsibility; unrelated changes belong in separate requests.

---

## Contributor Licence Agreement

Before a contribution can be accepted, the contributor signs the VERA Contributor Licence Agreement. The agreement is being prepared and will be published in this repository. Until then, contributions cannot be merged.

---

## Licence

By contributing to VERA, you agree that your contribution is licensed under the European Union Public Licence v1.2 (EUPL-1.2), the same licence that covers the engine itself. The licence is found in `LICENSE`. The Dutch version, of equal legal value, is found in `LICENTIE`.

---

<p align="center"><sub>© 2026 Era Digital | Eric Slangen | Public - Under Licence | ED-VERA-CTRB-001 | Version 0.1</sub></p>