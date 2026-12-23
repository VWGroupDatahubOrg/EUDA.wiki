# Latest Release

Find the current production version of the **EU Data Act B2C** service and a short overview of recent changes. Full details and required actions are documented in the release notes for each version.

## Current Production Version

| | |
| --- | --- |
| **Version** | **2.0.1** |
| **Release type** | Patch |
| **Release date** | 15 December 2026 |
| **Status** | Live |
| **Breaking change** | No |

### What's changing?

**Improved continuous data delivery**

We have implemented the first architectural changes to our continuous data delivery, which takes place every 15 minutes. As a result, we no longer expect any relevant delay between the time vehicle data reaches our backend and the time it is made available to you.

### Do I need to take action?

No action is required.

**[Read the full Release Notes for version 2.0.1](Release%E2%80%90Notes%E2%80%902.0.1)** for the complete description and impact.

## Previous Release: 2.0.0

| | |
| --- | --- |
| **Version** | **2.0.0** |
| **Release type** | Major |
| **Release date** | 14 December 2026 |
| **Breaking change** | Yes: Identity Kit (IDK) authentication |

**Increased availability of Continuous Data**

Additional continuous vehicle data points are available for eligible **single-user vehicles**, meaning one registered primary user and no additional registered users. The affected data points are identified in the [Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html) with the condition **"Single-user vehicle."**

To receive the additional data, eligible users must **end their existing continuous data subscription and create a new one**. The expanded availability does not automatically apply to existing subscriptions. This change applies to **Continuous Data**, not Historical Data.

**Identity Kit (IDK) breaking change**

Changes to the authentication process may affect existing open-source integrations. Integrations that rely on the previous authentication behavior may require adjustments.

**[Read the full Release Notes for version 2.0.0](Release%E2%80%90Notes%E2%80%902.0.0)** for the complete description, impact and actions required.

## Version History

| Version | Release type | Release date | Release notes |
| --- | --- | --- | --- |
| **2.0.1** | Patch | 15 December 2026 | [Release Notes 2.0.1](Release%E2%80%90Notes%E2%80%902.0.1) |
| **2.0.0** | Major | 14 December 2026 | [Release Notes 2.0.0](Release%E2%80%90Notes%E2%80%902.0.0) |
| **1.0.0** | Baseline | Not assigned retrospectively | No separate historical release notes were published |

The EU Data Act B2C service was already live before we introduced consistent versioning. We use **1.0.0** to identify that previous production state. This does not mean that the service originally launched with version 1.0.0.

We publish only confirmed production changes as released. For information about ongoing technical problems, see [Known Issues](Known-Issues).

## More information

- [Release Notes Overview](Release-Notes)
- [Release History](Release-History)
- [Breaking Changes & Deprecations](Breaking-Changes-and-Deprecations)
- [Frequently Asked Questions](FAQ)
- [Reporting an Issue](Reporting-an-Issue)

For questions or technical issues, use the [EU Data Act Portal](https://eu-data-act.vwgroup-datahub.com/) or email [euda-support@cariad.technology](mailto:euda-support@cariad.technology).
