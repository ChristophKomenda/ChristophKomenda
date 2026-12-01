# Christoph Komenda

**UX/UI Designer & Product Engineer**

Digital Products · E-Commerce · Frontend · Open Source Engineering

I design and build user-centered digital products that connect intuitive
experiences with reliable technology — from e-commerce customer journeys
to local-first IoT, hardware integrations and developer tools.

My background combines UX/UI design, frontend development, technical SEO,
conversion optimization and maintainable software engineering.

[**Portfolio**](https://christophkomenda.de) ·
[**View CV (PDF)**](https://christophkomenda.de/wp-content/uploads/2026/10/CV_Christoph_Komenda.pdf) ·
[**Explore repositories**](https://github.com/ChristophKomenda?tab=repositories)

Open to digital product, UX/UI, frontend and e-commerce opportunities,
selected freelance projects and open-source collaboration.

---

## Engineering highlights

| Milestone | Evidence |
| --- | --- |
| **HACS acceptance** | [Official default repository inclusion](https://github.com/hacs/default/pull/12242) |
| **Published Python SDK** | [python-pironman on PyPI](https://pypi.org/project/python-pironman/) |
| **617 automated tests** | [283 integration tests](https://github.com/ChristophKomenda/pironman5-homeassistant-container/releases/tag/v1.9.3) + [334 SDK and toolkit tests](https://github.com/ChristophKomenda/python-pironman/releases/tag/v0.4.0) |
| **Physical validation** | Two Pironman 5 Max devices, 138/138 registry entities preserved |
| **Native Core candidate** | 25 local tests; 100% line and branch coverage in the recorded candidate |
| **Upstream collaboration** | [SunFounder](https://github.com/sunfounder/sf_rpi_status/pull/2), [Linux Dual WAN Failover](https://github.com/fidpa/linux-dual-wan-failover/pull/9), [Weishaupt](https://github.com/kraiz/hassio-weishaupt/pulls?q=is%3Apr+author%3AChristophKomenda) |

The Home Assistant Core candidate is under development.
It has not been submitted or accepted.

## Explore my work

[UX & e-commerce](#ux--e-commerce) ·
[Pironman ecosystem](#pironman-ecosystem) ·
[Infrastructure & IoT](#infrastructure--iot) ·
[Upstream contributions](#upstream-contributions) ·
[Skills](#skills--technologies)

## UX & e-commerce

I help businesses make complex digital journeys easier to understand,
navigate and complete.

| Project | Focus |
| --- | --- |
| **[DNATest.ch](https://dnatest.ch)** | E-commerce UX, product information, WooCommerce, SEO and CRO |
| **[SR Brennholzhandel](https://sr-brennholz.de)** | Mobile-first commerce, local SEO and customer contact journeys |
| **[Sabine Hett](https://sabinehett.de)** | Local discoverability, structured data and usability |
| **[Physio-Aktiv](https://physio-aktiv-ck.de)** | Accessible digital presence for health services |
| **[React frontend project](https://github.com/ChristophKomenda/final_project)** | Component-based frontend development |

[Explore my portfolio](https://christophkomenda.de) ·
[Professional experience and qualifications](https://christophkomenda.de/wp-content/uploads/2026/10/CV_Christoph_Komenda.pdf)

## Pironman ecosystem

**Flagship open-source project**

Making SunFounder Raspberry Pi hardware easier to monitor, control,
integrate and maintain through local-first software.

### From hardware integration to a reusable software ecosystem

```mermaid
flowchart TD
    API["SunFounder REST API"] --> SDK["python-pironman SDK"]
    SDK --> HACS["HACS integration"]
    SDK --> CORE["Home Assistant Core candidate"]
    SDK --> QA["API conformance toolkit"]
    QA -. "Compatibility evidence" .-> HACS
    QA -. "Compatibility evidence" .-> CORE
```

| Component | Purpose | Status |
| --- | --- | --- |
| [Pironman Home Assistant](https://github.com/ChristophKomenda/pironman5-homeassistant-container) | Hardware monitoring and control | Stable v1.9.3 |
| [python-pironman](https://github.com/ChristophKomenda/python-pironman) | Asynchronous Python API client | Stable v0.4.0 |
| [API conformance toolkit](https://github.com/ChristophKomenda/python-pironman/releases/tag/v0.4.0) | API validation, compatibility comparison and regression detection | Released |
| [IR receiver add-on](https://github.com/ChristophKomenda/home-assistant-addon) | Community-maintained infrared interoperability | Experimental |
| Home Assistant Core | Minimal native read-only integration | Local development |

### Engineering outcomes

- Published reusable Python SDK with typed device metadata and structured API errors.
- Automated builds, type checking, regression tests and PyPI Trusted Publishing.
- Capability-aware hardware monitoring and local hardware control.
- Identity-bound device verification during setup, polling and writes.
- Native Home Assistant tests for registry integrity, malformed telemetry,
  recovery and multi-device isolation.
- Read-only API conformance testing and vendor compatibility reporting.
- Controlled production upgrades, backups and rollback procedures.

<details>
<summary><strong>Validation results and compatibility scope</strong></summary>

| Validation | Recorded result |
| --- | ---: |
| HACS regression tests | 283/283 |
| Python SDK tests | 200/200 |
| Conformance toolkit tests | 134/134 |
| SDK statement coverage | 100% |
| Toolkit statement coverage | 97.07% |
| Physical SDK conformance checks | 26/26 |
| Production config entries preserved | 2/2 |
| Production registry entities preserved | 138/138 |
| Observed sensor availability regressions | 0 |
| Local Core candidate tests | 25/25 |

Results refer to the recorded release and candidate validation,
not exhaustive testing across every supported deployment.

Physical validation covers two Pironman 5 Max devices.
Other hardware variants and release-specific HAOS compatibility
require further validation.

The API-reported Ethernet identity is not an immutable or
authenticated hardware identifier.

The Core candidate has not completed the official review process.

</details>

[**Explore the integration**](https://github.com/ChristophKomenda/pironman5-homeassistant-container) ·
[Latest stable release](https://github.com/ChristophKomenda/pironman5-homeassistant-container/releases/latest) ·
[Python SDK](https://pypi.org/project/python-pironman/)

## Infrastructure & IoT

Local-first tools that make complex infrastructure easier to observe,
understand and operate.

| Project | User benefit | Status |
| --- | --- | --- |
| [Infrastructure NOC](https://github.com/ChristophKomenda/infrastructure-noc) | Automatic discovery and native infrastructure dashboards | v1.1.0 |
| [Infrastructure HA Monitor](https://github.com/ChristophKomenda/infrastructure-ha-monitor) | Distributed monitoring, hardware health and incident correlation | v1.3.0 |
| [Powerline2MQTT](https://github.com/ChristophKomenda/powerline2mqtt) | Visibility into Powerline networks and MQTT freshness | v0.2.1 |
| [Windows2MQTT](https://github.com/ChristophKomenda/windows2mqtt) | Read-only Windows telemetry with MQTT Discovery | v0.2.1 |
| [Bitcoin Pi Node](https://github.com/ChristophKomenda/bitcoin-pi-node) | Raspberry Pi node deployment and guarded lifecycle control | Public project |
| [Bitcoin Node Monitor](https://github.com/ChristophKomenda/bitcoin-node-monitor) | Home Assistant node monitoring | Development |
| [Home Assistant Apps](https://github.com/ChristophKomenda/home-assistant-apps) | Centralized app distribution and versioned packages | Public repository |

<details>
<summary><strong>Selected infrastructure validation results</strong></summary>

- **Infrastructure NOC:** Native Lovelace dashboard strategy, automatic
  discovery, configurable filters, 33 Python unit tests, JavaScript
  strategy tests and physical Raspberry Pi validation.
  [Release evidence](https://github.com/ChristophKomenda/infrastructure-noc/releases/tag/v1.1.0)

- **Infrastructure HA Monitor:** 132 automated regression tests,
  optional Linux and Pironman health providers, hierarchical MQTT
  devices and cross-host incident correlation.
  [Release evidence](https://github.com/ChristophKomenda/infrastructure-ha-monitor/releases/tag/v1.3.0)

- **Windows2MQTT:** Nine operational hardware providers,
  57 published readings and 17 passing tests.
  Physical validation covers one HP ZBook Power G9.
  [Release evidence](https://github.com/ChristophKomenda/windows2mqtt/releases/tag/v0.2.1)

HACS-compatible repository structure does not imply official
catalog inclusion. See the individual repositories for current
installation requirements and compatibility limitations.

</details>

## Upstream contributions

I contribute reproducible findings, focused patches,
regression tests and technical documentation to upstream projects.

| Project | Contribution |
| --- | --- |
| [SunFounder](https://github.com/sunfounder/sf_rpi_status/pull/2) | Merged system, memory and swap diagnostics |
| [SunFounder firmware diagnostics](https://github.com/sunfounder/sf_rpi_status/pull/3) | Merged pressure and hardware health diagnostics |
| [Linux Dual WAN Failover](https://github.com/fidpa/linux-dual-wan-failover/pull/9) | IPv6 and dual-stack diagnostics adopted in v0.16.0 |
| [Weishaupt](https://github.com/kraiz/hassio-weishaupt/pulls?q=is%3Apr+author%3AChristophKomenda) | Hardware-validated protocol and monitoring contributions |
| [GroBro](https://github.com/robertzaage/GroBro/releases/tag/v2.8.2) | Released MQTT transport security and troubleshooting contributions |
| [SunFounder IR community listing](https://github.com/sunfounder/home-assistant-addon/pull/27) | Community add-on documentation and interoperability |

Adopted contributions are distinguished from directly merged PRs.
Open proposals do not imply upstream acceptance.

[View external pull requests](https://github.com/pulls?q=is%3Apr+author%3AChristophKomenda+-user%3AChristophKomenda)

## Skills & technologies

| Discipline | Tools and capabilities |
| --- | --- |
| **UX & Product Design** | Figma, Adobe CC, information architecture, prototyping, responsive design, user journeys |
| **Frontend & E-Commerce** | HTML, CSS, JavaScript, React, WordPress, WooCommerce, Shopify, Salesforce Commerce Cloud |
| **SEO & Analytics** | Technical SEO, Schema.org, GA4, GTM, Core Web Vitals, CRO |
| **Software Engineering** | Python, asyncio, aiohttp, REST APIs, typed models, pytest, Ruff, mypy |
| **Infrastructure & IoT** | Linux, Docker, Home Assistant, MQTT, Raspberry Pi, networking, systemd |
| **Quality & Delivery** | Git, GitHub Actions, CI/CD, PyPI, hardware validation, regression testing, release engineering |
| **Developer Experience** | Installation UX, technical documentation, maintainer collaboration, reusable SDKs |

## How I work

**Understand the problem → design the experience → build → validate → improve.**

I combine user-centered design with practical implementation
and evidence-based improvement.

- Make complex tasks easier to understand and complete.
- Reduce unnecessary installation and interaction friction.
- Build maintainable solutions with clear responsibilities.
- Validate changes using automated tests and real-world evidence.
- Distinguish released, experimental and proposed functionality.
- Collaborate openly and incorporate feedback.

## Let's build something useful

| Interested in | Next step |
| --- | --- |
| Hiring or product-team collaboration | [View my CV](https://christophkomenda.de/wp-content/uploads/2026/10/CV_Christoph_Komenda.pdf) |
| UX, web design or e-commerce projects | [Explore my portfolio](https://christophkomenda.de) |
| Technical collaboration | [Explore my repositories](https://github.com/ChristophKomenda?tab=repositories) |
| Pironman development | [Join the discussion](https://github.com/ChristophKomenda/pironman5-homeassistant-container/discussions) |

## Support open-source development

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/ChristophKomenda)

Voluntary sponsorship supports hardware compatibility testing,
documentation and sustainable open-source maintenance.

---

<details>
<summary>Detailed project evidence and historical milestones</summary>

The extended profile archive preserves previous engineering details,
client projects, validation results, limitations and source links.

- [Extended profile and engineering evidence](docs/profile-evidence-20261201-205635.md)
- [Earlier milestone history](docs/profile-evidence-2026-11-27.md)

Archived version numbers and historical statistics may differ
from current releases.

</details>

*Design thoughtfully. Build practically. Improve continuously.*
