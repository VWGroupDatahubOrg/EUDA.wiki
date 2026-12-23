# Breaking Changes & Deprecations

This page provides an overview of changes to the **EU Data Act B2C** service that may affect existing users or integrations, as well as any announced functionality that will be discontinued.

For complete information about a specific version, including its impact and required actions, follow the links to the individual release notes.

> **Scope:** This page covers EU Data Act **B2C** only. Planned changes are clearly distinguished from changes already released.

## Understanding the Terms

- **Breaking change:** A change that is not backward compatible and may require you or the maintainer of an integration to adapt an existing setup.
- **Deprecation:** An announcement that a feature or behavior is being phased out. Deprecation does not necessarily mean immediate removal; a removal date and migration guidance will be provided when confirmed.
- **Removal:** A feature or behavior is no longer supported or available after the specified release or date.

We use [Semantic Versioning](Release-Notes) (**MAJOR.MINOR.PATCH**) to communicate compatibility changes. Breaking changes generally require a new **MAJOR** version.

## Breaking Changes

### Identity Kit (IDK) Authentication Change

| Field | Details |
| --- | --- |
| **Version** | **2.0.0** |
| **Release date** | **14 December 2026** |
| **Status** | **Released** |
| **Affected functionality** | Authentication used by existing open-source integrations |
| **Breaking change** | **Yes** |
| **Affected versions** | **1.0.0** |
| **Migration required** | **Yes, for affected integrations** |

### What's changing?

Version 2.0.0 introduced changes to the Identity Kit (IDK) authentication process used by existing open-source integrations with the EU Data Act B2C service.

These changes are part of the production release and remain relevant for integrations that have not yet been updated.

### What is the impact?

Existing open-source integrations that depend on the previous authentication behavior may no longer work as expected.

Whether you are affected depends on the integration you use and how it handles authentication.

### What action is required?

If you use an open-source integration:

1. Check whether your integration supports the updated authentication process.
2. Review compatibility information and updates provided by the integration maintainer.
3. Update or adjust your integration if required.
4. If authentication problems persist, see [Reporting an Issue](Reporting-an-Issue).

No general technical migration guide is currently provided for the affected authentication mechanism.

We do not recommend unverified authentication workarounds.

**[Read the full Release Notes for version 2.0.0](Release‐Notes‐2.0.0)**.

## Current Version: 2.0.1

The current production version is **2.0.1**, released on **15 December 2026**.

Version 2.0.1 improves continuous data delivery through initial architectural optimizations.

This release does not introduce additional breaking changes.

| Field | Details |
| --- | --- |
| **Version** | **2.0.1** |
| **Release date** | **15 December 2026** |
| **Release type** | Patch |
| **Breaking change** | No |
| **Migration required** | No |
| **Action required** | No action required |

The Identity Kit authentication changes introduced with version 2.0.0 remain applicable.

**[Read the full Release Notes for version 2.0.1](Release‐Notes‐2.0.1)**.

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

Version 2.0.0 also increased the availability of **Continuous Data** for eligible single-user vehicles.

Additional data points are available when:

- One main user is registered for the vehicle.
- No additional users are registered for the vehicle.

To access the additional data, eligible users must:

1. Ensure their vehicle meets the single-user condition.
2. End their existing continuous data subscription.
3. Create a new continuous data subscription.
4. Refer to the Data Dictionary for details on the available data points.

The expanded data availability is not automatically applied to existing subscriptions.

Creating a new subscription alone does not guarantee access to the additional data. The vehicle must also meet the single-user condition.

This is an **action required to obtain the expanded data set**, but it is separate from the **IDK authentication breaking change** described above.

See the [Release Notes for version 2.0.0](Release‐Notes‐2.0.0) and the [Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html) for details.

## Stay Informed

- [Latest Release](Latest-Release): The current production version.
- [Release History](Release-History): A chronological list of released versions.
- [Release Notes Overview](Release-Notes): How releases and version numbers are documented.
- [Known Issues](Known-Issues): Technical problems that are still being investigated.
- [Frequently Asked Questions](FAQ): Common questions and practical guidance.

For questions or technical issues, use the support function in the [EU Data Act Portal](https://eu-data-act.vwgroup-datahub.com/) or email [euda-support@cariad.technology](mailto:euda-support@cariad.technology).

*This page documents confirmed production changes. Planned breaking changes, deprecations and removals will only be announced when sufficient information is available.*
