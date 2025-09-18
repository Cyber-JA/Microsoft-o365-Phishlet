# All in 1 Microsoft Phishlet for Evilginx2

> **Warning:** This document describes the *intended use and structure* of a configuration file for **authorized phishing simulation exercises** used for security awareness and training. Use only with explicit written permission from the organization. Never target external parties, third-party customers, or individuals who have not consented to participate.

## Table of contents

- [Purpose](#purpose)  
- [Scope & Authorization](#scope--authorization)  
- [How to use this document](#how-to-use-this-document)  
- [High-level file overview](#high-level-file-overview)  
- [YAML field reference (non-actionable)](#yaml-field-reference-non-actionable)  
- [Change log](#change-log)  
- [License](#license)  
- [Disclaimer](#disclaimer)

---

## Purpose

This repository documents a configuration file used for **simulated phishing exercises** carried out by an organization's security team. The goals of these exercises are to:

- Increase staff awareness about phishing.
- Measure and improve detection and reporting rates.
- Provide targeted training to those who interact with simulated messages.

This README intentionally documents the *intent* and structure of the configuration only — it does **not** include operational steps, deployment instructions, or any technical details that would enable interception, credential capture, or misuse.

---

## Scope & Authorization

Before any simulation is run, ensure the following are in place:

- Written authorization from an appropriate senior authority (e.g., CISO, Security Manager).
- A clearly defined scope: target groups, explicit exclusions, timeline, and allowed techniques.
- A communications/rollback plan and a notification path for operations teams (helpdesk, SOC).
- Confirmation that all domains, accounts, and infrastructure used for testing are owned by the testing team or explicitly provided for testing.

Keep authorization artifacts (signed emails, scope documents) with the test records.

---

## How to use this document

- Use this README to understand the purpose of the file and what each top-level field represents.
- This is a documentation artifact for auditors, security team members, compliance reviewers, and stakeholders.
- Operational runbooks, deployment procedures, and tooling are intentionally out of scope and must remain in internal, access-controlled documentation available only to authorized personnel.

---

## High-level file overview

At a high level, the configuration file typically contains:

- **Metadata**: `name`, `author`, `min_ver` — descriptive fields for bookkeeping.
- **Redirect / Awareness Page**: `redirect_url` — the URL where participants are informed they took part in a simulation and provided learning resources.
- **Host mappings**: `proxy_hosts` — logical descriptions of which hostnames/pages the exercise emulates for training purposes.
- **Content substitutions**: `sub_filters` — high-level descriptions of content transformations used to route users to the awareness page or to adapt simulated content.
- **Token identifiers**: `auth_tokens` — names or identifiers recorded for analysis and privacy review.
- **Credential markers**: `credentials` — patterns or markers used to detect that credential input occurred (for metric collection only).
- **Logical entrypoints**: `login` — bookkeeping of the logical login entrypoint covered by the simulation.

This README purposefully avoids including deployment commands, runtime behavior, or configuration values that would enable unauthorized use.

---

## YAML field reference (non-actionable)

Below are safe, general descriptions of commonly found top-level fields. These descriptions are informational only and do **not** show actionable examples.

### `name`, `author`, `min_ver`
- `name`: Human-readable identifier for this simulation configuration.
- `author`: Team or individual responsible for the configuration.
- `min_ver`: Minimum supported version of the internal simulation framework for compatibility tracking.

### `redirect_url`
- The post-exercise awareness page (internal URL) where participants see the debrief and learning materials.

### `proxy_hosts`
- Logical mappings used for reporting and approval. Typical metadata per mapping:
  - `phish_sub`: friendly alias used in documentation.
  - `orig_sub`: the original subdomain being emulated (for transparency).
  - `domain`: the service domain being referenced for awareness reporting.
  - `session`, `is_landing`: bookkeeping flags used for reporting scope.

### `sub_filters`
- High-level descriptions of content transformations applied to simulation assets or pages to ensure participants are routed to the awareness page. Document what is transformed and why, without including implementation details.

### `auth_tokens`
- A list of token or cookie names that are relevant for analysis. These entries are recorded to ensure the simulation does not capture or misuse real tokens from third-party services.

### `credentials`
- Patterns or markers used to detect credential submission events. In legitimate exercises, **do not store raw credentials**; capture only anonymous indicators (e.g., event timestamp, participant id, hashed marker) per the organization’s data policy.

### `login`
- Logical entrypoint metadata that helps classify which login flow the simulation covers for report aggregation.

---

## Change log

- **v1.0** — Template created to document authorized phishing simulation configurations (non-actionable).

(Add subsequent entries here with dates and a short summary of changes.)

---

## License

This document and the templates herein are provided for internal, authorized use only. Do not distribute or use these materials to target external parties or systems without explicit, written authorization. Choose and attach an appropriate organizational license or usage policy that enforces these restrictions.

---

## Disclaimer

This template is provided for **educational and authorized internal use only**. The author and contributors are **not responsible** for any misuse or harm resulting from the application of these materials. It is the responsibility of the repository owner and operators to ensure all activities comply with applicable laws, regulations, and organizational policies, and to obtain and retain explicit written authorization before conducting any simulations.

If you are unsure about the legality or ethics of an intended activity, stop and consult your legal or compliance team.

