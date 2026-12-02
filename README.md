# Christoph Komenda

**UX/UI Designer & Product Engineer**

Digital Products · E-Commerce · Frontend · Open Source Engineering

## Design for people. Build for reliability. Improve with evidence.

I make complex digital products easier to understand,
use and maintain.

My work connects user-centered design, behavior-informed customer
journeys, frontend development and reliable software engineering —
from e-commerce experiences to local-first IoT and developer tools.

- **Design for people:** reduce friction and make complex interactions intuitive.
- **Build for reliability:** turn product ideas into maintainable, tested software.
- **Improve with evidence:** validate decisions through real-world feedback and measurable outcomes.

**Open to UX/UI, digital product, frontend and e-commerce
opportunities, selected freelance projects and open-source
collaboration.**

[**Explore my portfolio**](https://christophkomenda.de) ·
[**View CV (PDF)**](https://christophkomenda.de/wp-content/uploads/2026/10/CV_Christoph_Komenda.pdf)

## Find the work relevant to you

| If you are interested in… | Start here |
| --- | --- |
| Hiring or product-team collaboration | [UX & e-commerce](#ux--e-commerce) · [Skills](#skills--technologies) |
| Local-first software and reusable APIs | [Pironman ecosystem](#pironman-ecosystem) |
| Infrastructure monitoring and automation | [Infrastructure & IoT](#infrastructure--iot) |
| Engineering quality and collaboration | [Engineering highlights](#engineering-highlights) · [Upstream contributions](#upstream-contributions) |

---

## Engineering highlights

| Milestone | Evidence |
| --- | --- |
| **HACS acceptance** | [Official default repository inclusion](https://github.com/hacs/default/pull/12242) |
| **Published Python SDK** | [python-pironman v0.5.0 on PyPI](https://pypi.org/project/python-pironman/0.5.0/) |
| **Automated regression testing** | [293 integration tests and 96 subtests](https://github.com/ChristophKomenda/pironman5-homeassistant-container/releases/tag/v1.10.0) |
| **Automated quality assurance** | [Release PR #41](https://github.com/ChristophKomenda/pironman5-homeassistant-container/pull/41): 21 successful CI checks |
| **Physical validation** | Two Pironman 5 Max devices, 26 successful read-only API conformance checks |
| **Registry compatibility** | 138/138 entities and 3/3 devices preserved in isolated validation |
| **Native Home Assistant Core** | [Official integration PR #196000](https://github.com/home-assistant/core/pull/196000), submitted and open for review |
| **Product experience** | [Behavior-informed onboarding and documentation](https://github.com/ChristophKomenda/pironman5-homeassistant-container) |
| **Upstream collaboration** | [SunFounder](https://github.com/sunfounder/sf_rpi_status/pull/2), [Linux Dual WAN Failover](https://github.com/fidpa/linux-dual-wan-failover/pull/9), [Weishaupt](https://github.com/kraiz/hassio-weishaupt/pulls?q=is%3Apr+author%3AChristophKomenda) |

The native Home Assistant Core integration has been submitted
for official review. It has not been merged or accepted.

Release validation is scoped to the documented test environments.
Isolated hardware validation is not a production deployment.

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

### Flagship open-source product

> Stay informed. Stay in control. Stay local.

Making SunFounder Raspberry Pi hardware easier to monitor,
control, integrate and maintain through local-first software.

This project brings together product strategy, UX design,
behavior-informed onboarding, reusable software architecture
and evidence-based quality engineering.

| User need | Product response |
| --- | --- |
| Understand hardware health | Native monitoring and diagnostic entities |
| Maintain control | Local hardware controls and automations |
| Get started easily | HACS distribution and guided onboarding |
| Update with confidence | Registry validation and documented release evidence |
| Extend and integrate | Reusable Python SDK and API conformance toolkit |

[Explore the product](https://github.com/ChristophKomenda/pironman5-homeassistant-container)
· [Latest release](https://github.com/ChristophKomenda/pironman5-homeassistant-container/releases/tag/v1.10.0)

### From hardware integration to a reusable software ecosystem

```mermaid
flowchart TD
    API["SunFounder REST API"] --> SDK["python-pironman SDK"]
    SDK --> HACS["HACS integration v1.10.0"]
    SDK --> CORE["Native Core PR #196000"]
    SDK --> QA["API conformance toolkit"]
    QA -. "Compatibility evidence" .-> HACS
    QA -. "Compatibility evidence" .-> CORE
```

| Component | Purpose | Status |
| --- | --- | --- |
| [Pironman Home Assistant](https://github.com/ChristophKomenda/pironman5-homeassistant-container) | Hardware monitoring and control | [v1.10.0](https://github.com/ChristophKomenda/pironman5-homeassistant-container/releases/tag/v1.10.0) |
| [python-pironman](https://github.com/ChristophKomenda/python-pironman) | Asynchronous Python API client | [v0.5.0](https://github.com/ChristophKomenda/python-pironman/releases/tag/v0.5.0) |
| [API conformance toolkit](https://github.com/ChristophKomenda/python-pironman/releases/tag/v0.4.0) | API validation, compatibility comparison and regression detection | Released |
| [IR receiver add-on](https://github.com/ChristophKomenda/home-assistant-addon) | Community-maintained infrared interoperability | Experimental |
| [Home Assistant Core PR #196000](https://github.com/home-assistant/core/pull/196000) | Minimal native read-only integration | Submitted; open for review |

### Product and engineering outcomes

- Published reusable Python SDK with typed device metadata and structured API errors.
- Shared numeric telemetry validation across the SDK and HACS integration.
- Automated builds, regression tests and PyPI Trusted Publishing.
- Coverage reporting, dependency audits and machine-readable engineering evidence.
- Capability-aware hardware monitoring and local hardware control.
- Identity-bound device verification during setup, polling and writes.
- Native Home Assistant setup, unload, reload and first-refresh regression tests.
- Read-only API conformance testing and vendor compatibility reporting.
- Isolated baseline and candidate validation using copied registry data.
- Behavior-informed onboarding, clear installation prompts and first-success feedback.
- Transparent compatibility boundaries and safe upgrade guidance.
- Submitted native integration for official Home Assistant Core review.

<details>
<summary><strong>Validation results and compatibility scope</strong></summary>

### Current release validation

| Validation | Recorded result |
| --- | ---: |
| HACS regression tests (v1.10.0) | 293/293 |
| HACS subtests (v1.10.0) | 96/96 |
| Release PR #41 CI checks | 21/21 |
| Physical Pironman 5 Max devices | 2 |
| Read-only SDK conformance checks | 26/26 |
| Isolated configuration entries preserved | 2/2 |
| Isolated registry entities preserved | 138/138 |
| Isolated registry devices preserved | 3/3 |
| Observed sensor availability regressions | 0 |

[HACS v1.10.0 validation evidence](https://github.com/ChristophKomenda/pironman5-homeassistant-container/releases/tag/v1.10.0)
· [SDK v0.5.0 release](https://github.com/ChristophKomenda/python-pironman/releases/tag/v0.5.0)

The integration now uses SDK v0.5.0 and its shared numeric
measurement contract.

The submitted native Core candidate remains pinned to SDK v0.4.0.
Its official review process is separate from the HACS release cycle.

### Historical validation

| Validation | Recorded result |
| --- | ---: |
| HACS regression tests (v1.9.4) | 290/290 |
| HACS subtests (v1.9.4) | 96/96 |
| HACS Python formatting (v1.9.4) | 51/51 files |
| SDK v0.4.0 tests | 200/200 |
| Conformance toolkit v0.4.0 tests | 134/134 |
| SDK statement coverage (v0.4.0) | 100% |
| Toolkit statement coverage (v0.4.0) | 97.07% |
| Recorded local Core candidate tests | 25/25 |

Historical production validation:
[HACS v1.9.3](https://github.com/ChristophKomenda/pironman5-homeassistant-container/releases/tag/v1.9.3).

### Validation boundaries

- v1.10.0 was validated in isolated Home Assistant instances.
- No production deployment of v1.10.0 was performed.
- Physical hardware control operations were not revalidated for this release.
- Additional hardware models still require real-device verification.
- Coverage statistics describe the recorded test scope.
- The API-reported Ethernet identity is not an immutable or authenticated hardware identifier.
- The official Core PR remains open; submission does not imply acceptance.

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
| [Home Assistant Core](https://github.com/home-assistant/core/pull/196000) | Submitted native read-only Pironman integration; open for review |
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
| **UX & Product Design** | Figma, Adobe CC, information architecture, behavior-informed design, prototyping, responsive design, user journeys |
| **Frontend & E-Commerce** | HTML, CSS, JavaScript, React, WordPress, WooCommerce, Shopify, Salesforce Commerce Cloud |
| **SEO & Analytics** | Technical SEO, Schema.org, GA4, GTM, Core Web Vitals, CRO |
| **Software Engineering** | Python, asyncio, aiohttp, REST APIs, typed models, pytest, Ruff, mypy |
| **Infrastructure & IoT** | Linux, Docker, Home Assistant, MQTT, Raspberry Pi, networking, systemd |
| **Quality & Delivery** | Git, GitHub Actions, CI/CD, PyPI, hardware validation, regression testing, release engineering |
| **Developer Experience** | Installation UX, technical documentation, maintainer collaboration, reusable SDKs |

## How I work

Understand → Design → Build → Validate → Improve

I connect user-centered design with practical implementation
and evidence-based product development.

| Principle | In practice |
| --- | --- |
| Understand the user | Identify needs, context and unnecessary friction |
| Design for behavior | Make useful actions easy to understand and complete |
| Build for reliability | Create maintainable solutions with clear responsibilities |
| Validate with evidence | Combine automated tests and real-world observations |
| Communicate transparently | Distinguish released, experimental and proposed functionality |
| Improve continuously | Incorporate feedback and collaborate with maintainers |

The goal is not simply to ship more features.
It is to make useful products easier to discover, adopt,
trust and maintain.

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

*Design for people. Build for reliability. Improve with evidence.*
