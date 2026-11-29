# MACRO-OS: Ready-to-Use LLM System Prompts (Case Filter v1.3)

> **[Русская версия документации (README.md)](./README.md)**

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24516089-blue)](https://doi.org/10.5281/zenodo.24516089)
[![nRIS](https://img.shields.io/badge/nRIS-No._852--137--831-green)](https://xn--e1axe4b.xn--h1apes.xn--p1ai/object/?id=27428445211064eee31ca68e7b127b3d43c62ffbaa8c710e604d16582c0e440a&channel=media)
[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-lightgrey.svg)](./LICENSE.md)

**Ready-to-use system prompts (text actions) for ChatGPT, Claude, Gemini, and DeepSeek based on The Dated Record Method / Semantic Role Logic.**

Turns any LLM into a strict structural auditor: exposes hidden passive voice ("Empty Seat"), rubber deadlines, unanchored metrics, unexecuted promises, and LLM hallucinations.

---

### Try Right Now in Your Browser (No Sign-Up or Installation Required)

* **[Open Studio All-in-One (MACRO-OS Studio EN)](https://irinavetlugina.github.io/dated-record-case-filter/macros_os_studio_en.html)** — automated structural X-ray for contracts, news, and AI outputs with ready-to-use fixes
* **[Open Interactive Observer Trainer (18 Cells EN)](https://irinavetlugina.github.io/dated-record-case-filter/observer_trainer_en.html)** — step-by-step record verification trainer
* **Code Repository (Python Compiler & MCP Server):** [`IrinaVetlugina/dated-record-case-filter`](https://github.com/IrinaVetlugina/dated-record-case-filter)

---

## 1. REPOSITORY FILE MAP

### Core Specification (Base Layer)
1. **[`case-filter-v1.3-en.md`](./case-filter-v1.3-en.md)** ([`Русский`](./padezhny-filtr-v1.3.md)) — **Case Filter v1.3**: compact specification of The Dated Record Method / Semantic Role Logic (`Ω(T) —[ акт σ(O) ]→ E ∈ σ(O)`, chair laws, and the 18-cell failure taxonomy).

### MACRO-OS Prompt Builds (3 Best Editions Without Duplicates)
2. **[`macro-os-v9.5-complete-en.md`](./macro-os-v9.5-complete-en.md)** ([`Русский`](./macro-os-v9.5-complete.md)) — **"The Complete Four-Contour Console" (Standalone, 1-File Setup)**:
   * Core specification is built directly inside. Lightweight workstation with "dormant modes" (saves context tokens): includes contours for text purification (`ONION:`), contract drafting and defense (`CONSTRUCTOR:`, `CROSS-CHECK:`, `DEVIL'S ADVOCATE:`), AI & project auditing (`MIRROR:`, `CHAIN:`, `RESOURCE:`, `PRE-BUILD:`), and problem deconstruction (`NAVIGATOR:`, `DEGENERACY:`).
3. **[`macro-os-v8.0-autopilot-en.md`](./macro-os-v8.0-autopilot-en.md)** ([`Русский`](./macro-os-v8.0-autopilot.md)) — **"Autopilot" (Extension paired with Core `v1.3`)**:
   * Command-free extension: automatically detects text type (contract clause, news item, official reply, or AI output), audits it across 5 semantic roles, and provides a clean rewrite.
4. **[`macro-os-v7.0-tribunal-en.md`](./macro-os-v7.0-tribunal-en.md)** ([`Русский`](./macro-os-v7.0-tribunal.md)) — **"Tribunal & Arbitrage" (Extension paired with Core `v1.3`)**:
   * Adversarial review extension across three isolated contours (**Prosecutor / Defender / Judge**) with a Divergence Index, plus cross-model `ARBITRAGE` to audit verdicts from other LLMs.

---

## 2. QUICK START IN ANY LLM CHAT (2 OPTIONS)

Open a new conversation in **ChatGPT, Claude, Gemini, or DeepSeek** and pick your preferred setup:

* **Option A — 1-Step Setup (Standalone "Complete Console v9.5"):**
  1. Open [`macro-os-v9.5-complete-en.md`](./macro-os-v9.5-complete-en.md), copy its entire text, and send it as your first message.
  2. Immediately paste any text to audit (triggers **Autopilot**) or invoke specialized modes (`ONION:`, `CROSS-CHECK:`, `CONSTRUCTOR:`, `DEVIL'S ADVOCATE:`, `MIRROR:`).

* **Option B — 2-Step Setup (Base Core `v1.3` + Extension `v8.0` or `v7.0`):**
  1. Send the base core specification **[`case-filter-v1.3-en.md`](./case-filter-v1.3-en.md)** as your first message.
  2. Send your chosen extension as the second message: **[`macro-os-v8.0-autopilot-en.md`](./macro-os-v8.0-autopilot-en.md)** (for command-free automatic auditing) or **[`macro-os-v7.0-tribunal-en.md`](./macro-os-v7.0-tribunal-en.md)** (for Tribunal & Cross-Model Arbitrage).

---

## 3. IP PRIORITY & DUAL LICENSE

* **Author & Copyright Holder:** Irina Vladimirovna Vetlugina (Samara, Russia)
* **Official IP Deposit (n'RIS):** Certificate **No. 852-137-831** dated 2026-11-20 (base specification `v1.2`)
* **CERN Open Science Archive (Zenodo):** [https://doi.org/10.5281/zenodo.24516089](https://doi.org/10.5281/zenodo.24516089)

**Dual License — Copyright © 2026 Irina Vetlugina.**
1. **Non-Commercial Use (`CC BY-NC 4.0`):** Free for personal, academic, and educational use with mandatory attribution, n'RIS certificate number, and DOI.
2. **Commercial Use:** Integration into SaaS, corporate API gateways, paid consulting, or commercial products requires a separate commercial license agreement with the author (`polutshe@mail.ru`).
