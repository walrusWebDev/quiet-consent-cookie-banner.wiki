# Quiet Consent Wiki: Documentation & Roadmap

**Mission:** Quiet Consent is a lightweight WordPress plugin built on the philosophy that **user trust is paramount.** Our goal is to provide a privacy-first consent solution that is simple, theme-agnostic, and completely avoids deceptive practices (dark patterns).

---

## 1. ⚙️ Project Overview

| Feature | Description | Status |
| :--- | :--- | :--- |
| **Privacy-First Core** | No analytics load until explicit consent is given. | Complete (v1.1.1) |
| **Theme Agnostic** | Hooks into `wp_footer` for universal placement. | Complete (v1.1.1) |
| **User Control** | Allows users to easily change their consent choice. | **Planned (v1.2.0)** |

---

## 2. 🗺️ Documentation & Next Steps

This section details the internal architecture and future development plans.

* [**Setup Guide**](Setup): Configuration steps for adding your Google Analytics ID.
* [**Architecture & Code**](Architecture): Explains the PHP Action Hook implementation and the dynamic JS injection.
* [**Roadmap: Revisit Consent**](Roadmap-Revisit-Consent): Details the next major feature addition—giving users the ability to update their cookie choices. **(Current Focus)**

---

## 3. 💡 The Philosophy

> "Consent shouldn't be a dark pattern. For a site built on trust, a confusing cookie banner that tracks users by default is a non-starter. This plugin aligns technical implementation with brand values."
