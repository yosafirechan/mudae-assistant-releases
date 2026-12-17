<p align="center">
  <img src="docs/assets/github-banner.png" alt="Mudae Assistant — collection, automation, control" width="100%">
</p>

<h1 align="center">Mudae Assistant</h1>

<p align="center">
  <strong>Your collection. Your rhythm.</strong><br>
  A Windows desktop companion for your Mudae collection and automation.
</p>

<p align="center">
  <a href="https://github.com/yosafirechan/mudae-assistant-releases/releases/latest"><img src="https://img.shields.io/github/v/release/yosafirechan/mudae-assistant-releases?style=flat-square&amp;label=release&amp;color=D98298" alt="Latest published release"></a>
  <img src="https://img.shields.io/badge/platform-Windows-724250?style=flat-square" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/languages-PT--BR%20%2F%20EN--US-A59AA5?style=flat-square" alt="Languages: Portuguese (Brazil) and English (US)">
</p>

<p align="center">
  <a href="https://github.com/yosafirechan/mudae-assistant-releases/releases/latest/download/MudaeAssistant-Setup.exe"><strong>Download for Windows</strong></a>
  &nbsp; · &nbsp;
  <a href="#getting-started">Getting started</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/yosafirechan/mudae-assistant-releases/releases">Release notes</a>
</p>

<p align="center"><strong>English</strong> &nbsp; / &nbsp; <a href="README.pt-BR.md">Português (Brasil)</a></p>

---

## A clearer view of your Mudae routine

Explore your collection with **Harem Manager**, follow rolls and Kakera status, and configure the automation you use — in a desktop interface available in **English and Portuguese**.

This is the official **distribution and documentation repository**. Downloads are standalone Windows builds; the application source is maintained privately.

### Collection first. Controls within reach.

| Area | What you can do |
| :--- | :--- |
| **Harem Manager** | Browse a visual collection with search, filters, favorites and local sorting. Work with local edits, drafts, export and offline merge import. |
| **AutoRoll** | Run automated roll batches. The 2.0.6 release includes extra rolls reported as `(+N $us)` in `$tu`, bounded scheduling waits and retries after failures. |
| **Kakera** | Configure reaction colors. `$dk` status responses update Power, cost and the keys threshold without overwriting claim or roll state. |
| **Spheres** | Select each of the ten sphere colors individually, with controls in PT-BR and EN-US. |
| **Overview & settings** | Check available rolls including `$us` and confirmed Power values. Manage server and channel settings in the desktop interface. |

<sub>Feature summary based on published releases [1.0.31](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v1.0.31), [1.0.34](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v1.0.34), [2.0.0](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.0) and [2.0.6](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.6), with subsequent restrictions reflected below.</sub>

## Getting started

### 01 — Download

Get **[MudaeAssistant-Setup.exe from the latest release](https://github.com/yosafirechan/mudae-assistant-releases/releases/latest/download/MudaeAssistant-Setup.exe)**. The standalone Windows build bundles the application.

### 02 — Install or update

Run the installer for a new installation or to update an existing one. Personal data is excluded from the distributed package; the published update flow preserves user data.

### 03 — Explore at your pace

Start with your collection and the settings relevant to your server. Review the release notes for the version you install, including automation restrictions and known limitations.

> **Updating from 2.0.2 or 2.0.3?** Those installations still use the older update helper and may need a manual application close or a run of the latest installer. Installations on 2.0.4 or newer use the corrected update flow. [Read the published guidance →](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.6)

## In focus · 2.0.6

**More complete roll tracking, individual sphere controls, and Harem image fixes.**

- AutoRoll and Overview account for extra `$us` rolls; `$mk` remains informational.
- Ten sphere colors can be selected individually.
- Harem images from approved origins load directly in WebView2, alongside preventive scroll and cache fixes.
- Settings, startup, shutdown and communication between the interface and runtime received stability fixes.

[Read the complete 2.0.6 release notes →](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.6)

## Details, when you need them

<details>
<summary><strong>Availability and known limitations</strong></summary>

- The 2.0.6 release did **not** include operational acceptance with live Discord/RUN. Published local validation is not a guarantee of live service behavior.
- The reported light Kakera issue below ten keys was not reproduced as an independent defect. Harem scroll flicker reported on another machine was also not reproduced locally.
- Release 1.0.34 restored Harem read synchronization but kept **Apply order**, **Verify remote order** and destructive **replace** import blocked pending specific validation. Later published notes do not announce those blocks being lifted. Local editing, drafts, export and offline **merge** import remain documented features.
- Automation availability depends on authenticated identity and server policy; restricted servers may allow Harem Manager without ordinary automation.
- Assisted **Give** was removed in [1.0.33](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v1.0.33).

See the [published releases](https://github.com/yosafirechan/mudae-assistant-releases/releases) for version-specific behavior and limitations.

</details>

<details>
<summary><strong>Updates and artifact verification</strong></summary>

Updates use an **Ed25519-signed manifest**, **SHA-256 hashes** and a package file allowlist. Published update notes describe rollback and preservation of user data. Distributed artifacts exclude source code, personal configuration, databases, credentials and logs.

The signed manifest authenticates update artifacts; it is **not an Authenticode signature on the installer**. Published notes state that Authenticode signing is unavailable.

Older installations that trust only the previous Ed25519 key require a manual transition using the installer and the verification guidance in the [2.0.0 release notes](https://github.com/yosafirechan/mudae-assistant-releases/releases/tag/v2.0.0).

</details>

<details>
<summary><strong>Privacy, security and terms</strong></summary>

Read the [Privacy Policy](PRIVACY.md), [Security Policy](SECURITY.md) and [Terms of Use](TERMS_OF_USE.md) before using the application. Keep credentials and personal data out of public issues.

</details>

## Documentation & support

| Looking for… | Go to |
| :--- | :--- |
| **Downloads and current instructions** | [Latest published release](https://github.com/yosafirechan/mudae-assistant-releases/releases/latest) |
| **What changed** | [Release history](https://github.com/yosafirechan/mudae-assistant-releases/releases) |
| **A problem to report** | [GitHub Issues](https://github.com/yosafirechan/mudae-assistant-releases/issues) — include the version and steps to reproduce |
| **Policies** | [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [Terms of Use](TERMS_OF_USE.md) |

---

<p align="center">
  <strong>Mudae Assistant</strong><br>
  <sub>Collection · Automation · Control</sub><br><br>
  <a href="README.pt-BR.md">Ler em português</a>
</p>