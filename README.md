# All in 1 Microsoft Phishlet for Evilginx2

> **Warning:** This document describes the *intended use and structure* of a configuration file for **authorized phishing simulation exercises** used for security awareness and training. Use only with explicit written permission from the organization. Never target external parties, third-party customers, or individuals who have not consented to participate.

## Table of contents

- [How to use this document](#how-to-use-this-document)  
- [High-level file overview](#high-level-file-overview)  
- [YAML field reference (non-actionable)](#yaml-field-reference-non-actionable)  
- [Change log](#change-log)  
- [License](#license)  
- [Disclaimer](#disclaimer)

---

## High-level file overview

At a high level, the configuration file typically contains:

- **Metadata**: `name`, `author`, `min_ver` — descriptive fields for bookkeeping.
- **Redirect Page**: `redirect_url` — the URL where redirected after successful completion of the authentication procedure.
- **Host mappings**: `proxy_hosts` — logical descriptions of which hostnames are emulated.
- **Content substitutions**: `sub_filters` — high-level descriptions of content transformations used to route users and to adapt simulated content.
- **Token identifiers**: `auth_tokens` — names or identifiers captured.
- **Credential markers**: `credentials` — patterns or markers used to detect that credential input occurred (for metric collection only).
- **Logical entrypoints**: `login` — bookkeeping of the logical login entrypoint covered by the simulation.


---

## YAML field reference

Below are safe, general descriptions of commonly found top-level fields. 

### `name`, `author`, `min_ver`
- `name`: Human-readable identifier for this configuration.
- `author`: individual responsible for the configuration.
- `min_ver`: Minimum supported version of the internal simulation framework for compatibility tracking.

### `redirect_url`
- page where users are redirect after successful login completion.

### `proxy_hosts`
- Logical mappings for the MITM-ing procedure. Typical metadata per mapping:
  - `phish_sub`: friendly alias used in documentation.
  - `orig_sub`: the original subdomain being emulated.
  - `domain`: the service domain being emulated.
  - `session`, `is_landing`: if enabled, allows to emulation within the URL resulting landing page and session management for token capture.

### `sub_filters`
- High-level descriptions of content transformations applied to simulated pages.

### `auth_tokens`
- A list of token or cookie names that are relevant for capture. 

### `credentials`
- Patterns or markers used to detect credential submission events.

### `login`
- Logical entrypoint that defines the domain and path where the login page on the phished website resides.

---

## Change log

- **v1.0** — Template created.

---

## License

This document and the templates herein are provided for internal, authorized use only. Do not distribute or use these materials to target external parties or systems without explicit, written authorization. Choose and attach an appropriate organizational license or usage policy that enforces these restrictions. I'm not responsible for any misuse or harm led by the information written in this document.

---

