<a id="top"></a>

<a href="https://brunnodev.store/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile/studio-banner.jpg" />
    <img src="assets/profile/studio-banner.gif" width="920" alt="Brunno Studio — open-source engineering portfolio" />
  </picture>
</a>

# Brunno Silveira

I build open-source tools for code review, CI triage, repository maintenance, and learning. My engineering work connects offshore electrical and instrumentation systems to software, from field signals and PLC logic to telemetry and operator interfaces.

[Portfolio](https://brunnodev.store/) · [LinkedIn](https://www.linkedin.com/in/brunnojob/) · [Email](mailto:contato@brunnodev.store) · [Tool demos](#tools-in-action) · [Project catalog](PROJECTS.md) · [Execution evidence](#evidence)

<a id="featured-open-source-tools"></a>
<a id="tools-for-the-developer-community"></a>
<a id="open-source-projects"></a>

## Open-source tools

- **[PatchScope](https://github.com/brunnojob/patchscope)** turns Git diffs into review checklists with file and line references. [Browser demo](https://brunnojob.github.io/patchscope/) · [GitHub Action](https://github.com/marketplace/actions/patchscope-diff-review) · [Integration guide](https://github.com/brunnojob/patchscope#github-actions) · [Contribute](https://github.com/brunnojob/patchscope/blob/main/CONTRIBUTING.md)
- **[CIFuse](https://github.com/brunnojob/cifuse)** groups CI failures by error code and file, with log evidence and investigation steps. [Browser workbench](https://brunnojob.github.io/cifuse/) · [GitHub Action](https://github.com/marketplace/actions/cifuse-ci-log-triage)
- **[RepoRelief](https://github.com/brunnojob/reporelief)** prioritizes repository maintenance by checking documentation, local links, test-file matches, and CI readiness. [Browser workbench](https://brunnojob.github.io/reporelief/)
- **[ForgeLabs](https://github.com/brunnojob/ForgeLabs)** turns failed GitHub Actions runs and check annotations into source-linked investigations. [Browser workbench](https://brunnojob.github.io/ForgeLabs/) · [GitHub Action](https://github.com/marketplace/actions/forgelabs-ci-evidence)
- **[DevStart Lab](https://github.com/brunnojob/devstart-lab)** teaches programming, Python, and Git through exercises that lead to a first pull request. [English](https://brunnojob.github.io/devstart-lab/?lang=en) · [Portuguese](https://brunnojob.github.io/devstart-lab/?lang=pt)
- **[SCADA Code Studio](https://github.com/brunnojob/scada-code-studio)** lets you inspect industrial control logic and recorded execution examples in the browser. [Open the studio](https://brunnojob.github.io/scada-code-studio/)
- **[RevScope](https://github.com/brunnojob/revscope)** is a searchable guide to tools and documentation for authorized reverse engineering. [Browse the catalog](https://brunnojob.github.io/revscope/)

<a id="all-projects"></a>

[Full project catalog](PROJECTS.md) · [All public repositories](https://github.com/brunnojob?tab=repositories)

## Tools in action

<details open>
<summary><strong>PatchScope · Inspect a staged change</strong></summary>

<a href="https://github.com/brunnojob/patchscope#before-a-commit">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/brunnojob/patchscope/main/docs/media/terminal-preview.png" />
    <img src="https://raw.githubusercontent.com/brunnojob/patchscope/main/docs/media/before-commit.gif" alt="PatchScope finds a breaking route change in a staged diff and opens the finding in the terminal" />
  </picture>
</a>

</details>

<details>
<summary><strong>CIFuse · Group repeated CI errors</strong></summary>

<a href="https://brunnojob.github.io/cifuse/#workbench">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile/cifuse-grouping.jpg" />
    <img src="assets/profile/cifuse-grouping.gif" alt="CIFuse opens error group TS2322 and shows three occurrences across two source files" />
  </picture>
</a>

</details>

<details>
<summary><strong>RepoRelief · Inspect a maintenance plan</strong></summary>

<a href="https://brunnojob.github.io/reporelief/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/profile/reporelief-preview.jpg" />
    <img src="https://raw.githubusercontent.com/brunnojob/reporelief/main/docs/assets/demo.gif" alt="RepoRelief previews a sample maintenance plan with file-level findings" />
  </picture>
</a>

</details>

<a id="engineering-leadership"></a>
<a id="offshore--industrial-projects"></a>

## Industrial and offshore engineering

I lead [RF Offshore](https://rf-offshore.com/) in offshore field operations and industrial systems, and [RF WALLMARKET](https://rfwallmarket.com/) in autonomous retail and operational technology. I work on PLC and SCADA workflows, instrument data, alarms, maintenance, and operational safety.

| Open-source project | What it does |
| --- | --- |
| [OFS2X](https://github.com/brunnojob/ofs2x-offshore-operations) · [Demo](https://brunnojob.github.io/ofs2x-offshore-operations/) | C++ crew eligibility, certificate checks, muster staffing, and timed drill replay. |
| [PLC Modbus Safety Controller](https://github.com/brunnojob/plc-modbus-safety-controller) · [Demo](https://brunnojob.github.io/plc-modbus-safety-controller/) | C++ motor permissives, trips, and reset decisions with an in-memory Modbus TCP gateway. |
| [Vibration Spectrum](https://github.com/brunnojob/c-offshore-vibration-spectrum) · [Quick start](https://github.com/brunnojob/c-offshore-vibration-spectrum#quick-start-zero-install--1-command) | C17 CLI for RMS, crest factor, peak frequency, and amplitude in vibration captures. |
| [Alarm Cascade Correlator](https://github.com/brunnojob/java-offshore-alarm-cascade-correlator) · [Quick start](https://github.com/brunnojob/java-offshore-alarm-cascade-correlator#quick-start-zero-install--1-command) | Java analysis of alarm cascades by equipment relationship and event time. |
| [Calibration Regression](https://github.com/brunnojob/csharp-offshore-calibration-regression) · [Quick start](https://github.com/brunnojob/csharp-offshore-calibration-regression#quick-start-zero-install--1-command) | C# weighted least squares for transmitter calibration, with uncertainty, residuals, and corrected readings. |

The quick-start guides include terminal replay commands and Windows instructions. The terminal replays use synthetic data and run without a connected PLC, SDK, or repository clone.

<a id="skills"></a>
<a id="engineering-toolkit"></a>
<a id="languages-i-use"></a>

## Engineering practice

C and Java are my foundation. I start with what a device can measure and what an operator needs to see. Then I design the protocol, data model, and interface and use tests and recorded runs to verify the result. [Field-to-interface diagram](assets/noir/signal-path-blue.png) · [Animated diagram](assets/noir/signal-path-blue.gif) · [Mobile diagram](assets/noir/signal-path-mobile-blue.png)

<details>
<summary>Technical toolkit and code examples</summary>

| Area | Tools and experience |
| --- | --- |
| Languages | C/C17, C++, Java, C#, TypeScript, Python, Ruby, Swift, Kotlin, IEC 61131-3 Structured Text |
| Software and data | Full-stack development, system design, API and banking integrations, PostgreSQL, SQLite, security, and testing |
| Field and cloud | PLC, SCADA, HMI, signal control, Modbus, PID, Arduino, ESP32, IoT, telemetry, MQTT, WebSockets, AWS, Oracle Cloud IoT, and Supabase |
| Product and operations | Mobile UX, Room, Android Keystore, local transactions, persistent sync queues, device states, field operations, Stone and Sunmi POS, QR payments, checkout, inventory, cash control, and role-based workflows |
| Collaboration and methods | Project management, technical writing, architecture and decision records, Cambridge C2 English, and RK4 numerical modeling |

**Source examples.** [C17 archive client](https://github.com/brunnojob/vercel-home-telemetry-api/tree/main/clients/c) · [C++ concurrent queue](https://github.com/brunnojob/cpp-safe-task-queue) · [Java balanced ledger](https://github.com/brunnojob/bank-crypto-ledger) · [C# inventory API](https://github.com/brunnojob/csharp-pantry-api) · [Kotlin field console](https://github.com/brunnojob/android-offshore-field-console) · [Swift inspection store](https://github.com/brunnojob/android-offshore-field-console/tree/main/ios) · [Ruby Git auditor](https://github.com/brunnojob/pair-extraordinaire-badge) · [Structured Text circuit exporter](https://github.com/brunnojob/eletrical-comands-and-teory)

</details>

<a id="evidence"></a>
<a id="execution-proof"></a>

## Execution evidence

[Verified runs and tested commits](docs/proof/INDEX.md) · [Operations archive](https://vercel-home-telemetry-api.vercel.app/laboratory.html) · [PatchScope walkthrough](https://brunnojob.github.io/patchscope/docs/launch/demo.html)

<details>
<summary>Field systems and workbench photos</summary>

- **RF Solutions × Stone POS.** [Terminal application](assets/projects/stone-pos-system.png)
- **Offshore Fleet POB platform.** [Personnel, drills, and lifeboat status](assets/projects/ofs-fleet-dashboard.jpg)
- **Arduino and ESP32 telemetry.** [Serial monitor](assets/projects/iot-esp32-serial.jpg) · [MQTT bridge](assets/projects/iot-python-mqtt.jpg) · [Supabase readings](assets/projects/iot-supabase-readings.jpg) · [Dashboard](assets/projects/iot-dashboard.jpg) · [Audit log](assets/projects/iot-audit-log.jpg)
- **Workbench.** [Workstation](assets/projects/just-for-fun-1.jpeg) · [Hardware prototype](assets/projects/just-for-fun-2.jpeg) · [Retail application](assets/projects/just-for-fun-3.jpeg)

</details>

<a id="github-activity-and-engineering-skills"></a>

## GitHub activity

[Contribution history](https://github.com/brunnojob#contributions) · [Live metrics and self-assessed engineering skills](assets/profile/profile-live.svg)

Original source and documentation are available under the [MIT license](LICENSE). Third-party dependencies and media retain their terms.
