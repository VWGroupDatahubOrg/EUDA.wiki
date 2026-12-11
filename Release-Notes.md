# Release Notes

This page explains how we document changes to the **EU Data Act B2C service** and how to find the notes for individual releases.

Release notes help you understand what has changed, whether the change affects your use of the service, and whether you need to take any action. They also provide a consistent record of product improvements, compatibility changes and resolved issues.

> **Scope:** This documentation covers the **B2C service for private vehicle users only**. B2B and B2T products are not documented here.

## How we version the B2C service

We use **Semantic Versioning (SemVer)** in the format **MAJOR.MINOR.PATCH**.

| Version component | When it changes | Example |
| --- | --- | --- |
| **MAJOR** | A release introduces a breaking or otherwise non-backward-compatible change that may require users or integrations to adapt. | `1.4.2` → `2.0.0` |
| **MINOR** | A release introduces new functionality in a backward-compatible way. | `1.4.2` → `1.5.0` |
| **PATCH** | A release contains backward-compatible bug fixes or minor corrections without new functionality. | `1.4.2` → `1.4.3` |

When a MAJOR or MINOR version increases, the version components to its right reset to zero.

The B2C service was already live before a consistent versioning process was introduced. **Version `1.0.0` is the retrospective baseline for the previous production state**, not a claim that the product first launched with that version. We begin structured public release documentation with **version `2.0.0`**. We do not invent detailed release histories for earlier changes.

Major changes are generally planned around the end of a Program Increment (PI). Minor and patch releases may occur at other times. The actual release date and contents are stated in the notes for each published version.

## How to read our release notes

**Each released version has its own wiki page.** The most recent published version appears first in the release list below.

Every version page follows the same structure:

1. **Release information:** Product, version, previous version, release date and release type.
2. **Summary:** A brief explanation of the release and its most important changes.
3. **What's changing?:** New features, improvements, fixes or changes in behavior.
4. **Impact:** What the changes mean for existing users, data requests and integrations.
5. **Action required:** Clear steps to take, or an explicit statement that no action is required.
6. **Compatibility:** Breaking-change status, affected versions and whether migration is required.
7. **Additional information:** Relevant documentation, migration guidance and workarounds where available.
8. **Known issues and support:** Links to outstanding issues and how to contact support.

A release may contain several changes. Where relevant, each major change has its own **What's changing?**, **Impact** and **Action required** sections so that you can quickly identify what matters to you.

**Only changes that have actually been deployed are described as released.** Planned functionality is not presented as available until its production release has been confirmed.

## Release history

The following is the starting point for our versioned release documentation:

| Version | Release date | Release type | Notes |
| --- | --- | --- | --- |
| **2.0.0** | To be confirmed upon production release | Major | Planned first individually documented release. A separate [Release 2.0.0](Release-Notes-2.0.0) page will contain its confirmed changes and required actions. |

The link to version `2.0.0` becomes active once its individual wiki page has been created. Additional releases will be added above it after publication.

## Template for individual release pages

The following template will be used for each release. It will be completed with confirmed release information, and sections that do not apply will be omitted.

```markdown
# EU Data Act B2C – Release X.Y.Z

**Product:** EU Data Act B2C  
**Version:** X.Y.Z  
**Previous version:** X.Y.Z  
**Release date:** DD Month YYYY  
**Release type:** Major / Minor / Patch

## Summary

[Brief description of the release and its main user-facing changes.]

## What's changing?

### 1. [Change title]

**What's changing?**

[Describe the new functionality, improvement, fix or changed behavior.]

**Impact**

[Explain the impact on users, existing requests, permissions or integrations.]

**Action required**

[Provide exact user steps, or state: No action is required.]

### 2. [Additional change, if applicable]

**What's changing?**

[Description.]

**Impact**

[Impact.]

**Action required**

[Steps or: No action is required.]

## Compatibility

- **Breaking change:** Yes / No
- **Affected versions:** [Version(s) / Not applicable]
- **Migration required:** Yes / No

## Additional information

- **Migration guidance:** [Link, if applicable]
- **Workaround:** [Description, if applicable]
- **Documentation:** [Relevant wiki links]

## Known issues

[Relevant outstanding issues, or link to the Known Issues page.]

## Support

For questions or technical issues, use the EU Data Act Portal or email
[euda-support@cariad.technology](mailto:euda-support@cariad.technology).
```

## Need help?

- [Frequently Asked Questions](FAQ)
- [Known Issues](Known-Issues)
- [Reporting an Issue](Reporting-an-Issue)
- [Help & Support](Help-and-Support)

*Release notes describe the public B2C product behavior and user impact. Internal deployment logs and internal release notes are not published in this wiki.*
