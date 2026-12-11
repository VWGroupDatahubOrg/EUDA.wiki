# Latest Release

Find the current production version of the **EU Data Act B2C** service and see what is coming next. This page provides a short overview; full details and required actions are documented in the release notes for each version.

## Current Production Version

| | |
| --- | --- |
| **Version** | **1.0.0** |
| **Status** | Current production baseline |
| **Release date** | Not assigned retrospectively |
| **Release notes** | No separate historical release notes were published |

The EU Data Act B2C service was already live before we introduced consistent versioning. We use **1.0.0** to identify that previous production state. This does not mean that the service originally launched with version 1.0.0.

## Upcoming Release: 2.0.0

> **Scheduled for 14 December 2026.** Version 2.0.0 has not yet been confirmed as deployed. The changes below are planned and should not be treated as already available.

| | |
| --- | --- |
| **Version** | **2.0.0** |
| **Release type** | Major |
| **Planned date** | 14 December 2026 |
| **Status** | Scheduled |
| **Breaking change** | Yes: Identity Kit (IDK) authentication |

### What's changing?

**Increased availability of Continuous Data**

Additional continuous vehicle data points will become available for eligible **single-user vehicles**, meaning one registered primary user and no additional registered users. The affected data points are identified in the [Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html) with the condition **“Single-user vehicle.”**

To receive the additional data after the release, eligible users must **end their existing continuous data subscription and create a new one**. The expanded availability does not automatically apply to existing subscriptions. This change applies to **Continuous Data**, not Historical Data.

**Identity Kit (IDK) breaking change**

Changes to the authentication process may affect existing open-source integrations. Integrations that rely on the previous authentication behavior may require adjustments after version 2.0.0 is released.

### Do I need to take action?

- **If you want the additional Continuous Data:** After the confirmed release, check that your vehicle meets the single-user condition, end your existing subscription and create a new one.
- **If you use an open-source integration:** Check for compatibility information and updates from the integration's maintainer. Adjustments may be necessary.
- **If neither change affects you:** No action is required solely because version 2.0.0 is planned.

**[Read the full Release Notes for version 2.0.0](Release‐Notes‐2.0.0)** for the complete description, impact and actions required.

## After the release

Once deployment is confirmed, this page will be updated to show **2.0.0 as the current production version**. The confirmed release date will also be recorded in [Release History](Release-History).

We publish only confirmed production changes as released. For information about ongoing technical problems, see [Known Issues](Known-Issues).

## More information

- [Release Notes Overview](Release-Notes)
- [Release History](Release-History)
- [Breaking Changes & Deprecations](Breaking-Changes-and-Deprecations)
- [Frequently Asked Questions](FAQ)
- [Reporting an Issue](Reporting-an-Issue)

For questions or technical issues, use the [EU Data Act Portal](https://eu-data-act.vwgroup-datahub.com/) or email [euda-support@cariad.technology](mailto:euda-support@cariad.technology).
