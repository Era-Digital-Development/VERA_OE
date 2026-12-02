<!--suppress HtmlDeprecatedAttribute -->
<p align="center">
  <img src="VERA_Logo.svg" alt="VERA Engine" width="300"/>
</p>

<h1 align="center">VERA</h1>

<p align="center"><strong>Verifiable Engine for Relatable Applications</strong></p>
<p align="center"><em>Wat waar is, hoeft zich niet te verbergen. Open van kern tot poort.</em></p>
<p align="center"><em>What is true has nothing to hide. Open from core to gate.</em></p>

---

## What Is VERA?

**VERA** is an open-source, modular infrastructure engine built in **C# (.NET 10)**. It is the foundation on which relatable applications run: software designed specifically for this engine, built from the ground up to rely on its modules.

The engine is **application-agnostic**. It provides system-level infrastructure only, and has no knowledge of what any application built on top of it actually does. Domain logic lives in the application, never in the engine.

Its name is Latin for *true*, and that is the standard it holds itself to. VERA is built exclusively from openly available code and libraries. Nothing inside it is hidden. What runs is what you can read.

---

## Architecture Philosophy

VERA speaks Latin. Every module carries a descriptive Latin name that states exactly what it does: `Vera.Nucleus` is the core, `Vera.Porta` the single gate, `Vera.Custos` the guard. These are not gods or myths, but plain descriptions in a language that belongs to no single country. Display names in other languages follow through localisation.

The engine is built on two guiding principles:

**Linux native, open by nature.**  
VERA is developed on Linux and built for client-server deployment. Servers run the engine; clients connect through a .NET client library that brings VERA to multiple platforms.

**Verified, never assumed.**  
Zero trust is not a feature but the starting point. Every workstation proves its identity through a key generated inside its own TPM — a key that never leaves the hardware. The server only signs the certificate, verifies through TPM attestation that the key is genuine, and issues certificates that are short-lived and renewed automatically. A device that leaves management simply expires. No manual installs, no manual checklists, no forgotten access.

---

## Core Design Principles

- **Modular and decoupled** — every module has a single responsibility and can evolve independently without breaking the core
- **Zero trust** — no component is trusted by default; no backdoor exists, for anyone
- **Native AOT** — compiled to a single native binary, without reflection and without JIT
- **No bloat** — lazy loading throughout; nothing runs until it is needed, nothing exists that does not earn its place
- **Accountable dependencies** — no full library for a single function; every dependency is registered, locked, and checked for known vulnerabilities
- **OOP by design** — encapsulation, abstraction, and single responsibility emerge naturally from the architecture

---

## Technical Overview

| Property | Detail |
|:---|:---|
| **Language** | C# (.NET 10 LTS) |
| **Compilation** | Native AOT — trimming warnings are treated as errors |
| **Platform** | Linux, client-server |
| **Clients** | .NET client library, multi-platform |
| **Workstation identity** | TPM-bound keys with mandatory attestation |
| **Namespaces** | `Vera.<Module>` |
| **Localisation** | i18n-prepared from day one |
| **Licence** | EUPL-1.2 |

---

## Current Status

VERA is in its earliest stage. The engine host, `Vera.Domus`, boots cleanly and compiles to a self-contained native binary of 1.1 MB, with full globalisation support. Development follows a disciplined, incremental approach: each component is fully understood and tested before the next is built.

To build and run:

```bash
dotnet run --project Engine/Vera.Domus
```

To publish a native binary (requires `clang` and `zlib`):

```bash
dotnet publish Engine/Vera.Domus -c Release -r linux-x64
```

---

## Documentation

Technical documentation is maintained in the `/Documentation` folder of this repository, following the Era Digital documentation system. All documents are in English and follow the `ED-[MAIN]-[SUB]-[NNN]` reference format.

---

## Licence & Ownership

**Initiated by:** Era Digital  
**© 2026 Era Digital. Public - Under Licence.**  
Licensed under the **European Union Public Licence v1.2 (EUPL-1.2)**. Anyone may use, study, modify, and distribute VERA. Any modified version that is distributed, or offered to others as a network service, remains open under the same licence. Improvements return to the public.

The English licence text is found in [`LICENSE`](LICENSE). The Dutch text, of equal legal value, is found in [`LICENTIE`](LICENTIE).

> *"Vertrouwen wordt niet gegeven.*  
> *Het wordt bewezen."*
>
> *"Trust is not given.*  
> *It is proven."*

---

<p align="center"><sub>© 2026 Era Digital | Eric Slangen | Public - Under Licence | ED-VERA-RDME-001 | Version 0.1</sub></p>