# Breaking Changes & Deprecations

This page provides an overview of changes to the **EU Data Act B2C** service that may affect existing users or integrations, as well as any announced functionality that will be discontinued.

For complete information about a specific version, including its impact and required actions, follow the links to the individual release notes.

> **Scope:** This page covers EU Data Act **B2C** only. Planned changes are clearly distinguished from changes already released.

## Understanding the terms

- **Breaking change:** A change that is not backward compatible and may require you or the maintainer of an integration to adapt an existing setup.
- **Deprecation:** An announcement that a feature or behavior is being phased out. Deprecation does not necessarily mean immediate removal; a removal date and migration guidance will be provided when confirmed.
- **Removal:** A feature or behavior is no longer supported or available after the specified release or date.

We use [Semantic Versioning](Release-Notes) (**MAJOR.MINOR.PATCH**) to communicate compatibility changes. Breaking changes generally require a new **MAJOR** version.

## Breaking Changes

### Upcoming: Identity Kit (IDK) Authentication Change

| Field | Details |
| --- | --- |
| **Version** | **2.0.0** |
| **Planned release date** | **14 December 2026** |
| **Status** | **Scheduled, not yet confirmed as released** |
| **Affected functionality** | Authentication used by existing open-source integrations |
| **Breaking change** | **Yes** |
| **Affected versions** | **1.0.0** |
| **Migration required** | **Yes, for affected integrations** |

**What's changing?**

Version 2.0.0 is planned to introduce changes to the Identity Kit (IDK) authentication process used by existing open-source integrations with the EU Data Act B2C service.

**What is the impact?**

Integrations that depend on the previous authentication behavior may no longer work as expected after the release. Whether you are affected depends on the integration you use and how it handles authentication.

**What action is required?**

If you use an open-source integration, be aware that adjustments may be necessary after version 2.0.0 is released. Check the integration maintainer's documentation and updates for compatibility information.

The precise technical migration steps have **not yet been confirmed for publication**. We will not recommend an unverified authentication workaround. If you experience a problem, see [Reporting an Issue](Reporting-an-Issue).

**[Read the full Release Notes for 2.0.0](Release‐Notes‐2.0.0)**.

## Deprecations & Removals

**There are currently no confirmed B2C deprecations or removals to announce on this page.**

When a deprecation is confirmed, we will document:

| Information | What you can expect |
| --- | --- |
| **Feature or behavior** | What is being deprecated or removed |
| **Announcement date** | When the change was announced |
| **Planned removal date or version** | When the feature is expected to become unavailable, if confirmed |
| **Impact** | Which users or integrations may be affected |
| **Recommended alternative** | What to use instead, if applicable |
| **Action required** | Steps to prepare or migrate |
| **Release notes** | Link to the version containing the change |

We will not list speculative removals or unconfirmed dates as committed plans.

## Other Changes in Version 2.0.0

Version 2.0.0 is also planned to increase the availability of **Continuous Data** for vehicles with one registered main user and no additional registered users. To access the additional data, eligible users will need to end their existing continuous data subscription and create a new one after the release.

This is an **action required to obtain the expanded data set**, but it is separate from the **IDK authentication breaking change** described above. See the [Release Notes for 2.0.0](Release‐Notes‐2.0.0) and the [Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html) for details.

## Stay Informed

- [Latest Release](Latest-Release): The current production version and upcoming changes.
- [Release History](Release-History): A chronological list of versions.
- [Release Notes Overview](Release-Notes): How releases and version numbers are documented.
- [Known Issues](Known-Issues): Technical problems that are still being investigated.
- [Frequently Asked Questions](FAQ): Common questions and practical guidance.

For questions or technical issues, use the support function in the [EU Data Act Portal](https://eu-data-act.vwgroup-datahub.com/) or email [euda-support@cariad.technology](mailto:euda-support@cariad.technology).

*This page describes planned release 2.0.0 changes as scheduled, not deployed. Public release communication remains subject to confirmation of production deployment and Legal & GDPR approval.*
