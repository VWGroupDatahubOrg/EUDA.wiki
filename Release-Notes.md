# Release Notes
<br>

This page explains how we document changes to the **EU Data Act B2C service** and how to find the notes for individual releases.
<br>

Release notes help you understand what has changed, whether the change affects your use of the service, and whether you need to take any action. They also provide a consistent record of product improvements, compatibility changes and resolved issues.
<br>

> **Scope:** This documentation covers the **B2C service for private vehicle users only**. B2B and B2T products are not documented here.
<br>

## Current Production Version
<br>

The current production version of the EU Data Act B2C service is **2.0.1**, released on **15 December 2026**.
<br>

This patch release improves continuous data delivery through initial architectural optimizations. We no longer expect any relevant delay between vehicle data reaching our backend and becoming available to users.
<br>

**No action is required from existing users.**
<br>

**[Read the Release Notes for version 2.0.1](Release‐Notes‐2.0.1)**
<br>

For a summary of the current production version, visit [Latest Release](Latest-Release).
<br>

## How We Version the B2C Service
<br>

We use **Semantic Versioning (SemVer)** in the format **MAJOR.MINOR.PATCH**.
<br>

| Version component | When it changes | Example |
| --- | --- | --- |
| **MAJOR** | A release introduces a breaking or otherwise non-backward-compatible change that may require users or integrations to adapt. | `1.4.2` → `2.0.0` |
| **MINOR** | A release introduces new functionality in a backward-compatible way. | `1.4.2` → `1.5.0` |
| **PATCH** | A release contains backward-compatible bug fixes or minor corrections without new functionality. | `1.4.2` → `1.4.3` |
<br>

When a MAJOR or MINOR version increases, the version components to its right reset to zero.
<br>

The B2C service was already live before a consistent versioning process was introduced. **Version `1.0.0` is the retrospective baseline for the previous production state**, not a claim that the product first launched with that version.
<br>

We began structured public release documentation with **version `2.0.0`**, released on **14 December 2026**. We do not invent detailed release histories for earlier changes.
<br>

Major changes are generally planned around the end of a Program Increment (PI). Minor and patch releases may occur at other times. The actual release date and contents are stated in the notes for each published version.
<br>

## How to Read Our Release Notes
<br>

**Each released version has its own wiki page.** The most recent published version appears first in the release list below.
<br>

Every version page follows the same structure:
<br>

1. **Release information:** Product, version, previous version, release date and release type.
2. **Summary:** A brief explanation of the release and its most important changes.
3. **What's changing?:** New features, improvements, fixes or changes in behavior.
4. **Impact:** What the changes mean for existing users, data requests and integrations.
5. **Action required:** Clear steps to take, or an explicit statement that no action is required.
6. **Compatibility:** Breaking-change status, affected versions and whether migration is required.
7. **Additional information:** Relevant documentation, migration guidance and workarounds where available.
8. **Known issues and support:** Links to outstanding issues and how to contact support.
<br>

A release may contain several changes. Where relevant, each major change has its own **What's changing?**, **Impact** and **Action required** sections so that you can quickly identify what matters to you.
<br>

**Only changes that have actually been deployed are described as released.** Planned functionality is not presented as available until its production release has been confirmed.
<br>

## Release History
<br>

The following versions have been released:
<br>

| Version | Release date | Release type | Key changes |
| --- | --- | --- | --- |
| **[2.0.1](Release‐Notes‐2.0.1)** | 15 December 2026 | Patch | Improved continuous data delivery through architectural optimizations. No breaking changes or user action required. |
| **[2.0.0](Release‐Notes‐2.0.0)** | 14 December 2026 | Major | Increased availability of Continuous Data for eligible single-user vehicles and Identity Kit (IDK) authentication breaking change. |
| **1.0.0** | Not assigned retrospectively | Baseline | Previous production state before structured versioning. No separate historical release notes were published. |
<br>

For a complete chronological overview, visit [Release History](Release-History).
<br>

## Template for Individual Release Pages
<br>

The following template is used for each release. It is completed with confirmed release information, and sections that do not apply may be omitted.
<br>

```markdown
# EU Data Act B2C – Release X.Y.Z
<br>
**Product:** EU Data Act B2C  
**Version:** X.Y.Z  
**Previous version:** X.Y.Z  
**Release date:** DD Month YYYY  
**Release type:** Major / Minor / Patch
<br>

## Summary
<br>
[Brief description of the release and its main user-facing changes.]
<br>

## What's changing?
<br>

### 1. [Change title]
<br>
**What's changing?**
<br>
[Describe the new functionality, improvement, fix or changed behavior.]
<br>

**Impact**
<br>
[Explain the impact on users, existing requests, permissions or integrations.]
<br>

**Action required**
<br>
[Provide exact user steps, or state: No action is required.]
<br>

### 2. [Additional change, if applicable]
<br>
**What's changing?**
<br>
[Description.]
<br>

**Impact**
<br>
[Impact.]
<br>

**Action required**
<br>
[Steps or: No action is required.]
<br>

## Compatibility
<br>
- **Breaking change:** Yes / No
- **Affected versions:** [Version(s) / Not applicable]
- **Migration required:** Yes / No
<br>

## Additional Information
<br>
- **Migration guidance:** [Link, if applicable]
- **Workaround:** [Description, if applicable]
- **Documentation:** [Relevant wiki links]
<br>

## Known Issues
<br>
[Relevant outstanding issues, or link to the Known Issues page.]
<br>

## Support
<br>
For questions or technical issues, use the EU Data Act Portal or email
[euda-support@cariad.technology](mailto:euda-support@cariad.technology).
```

<br>

## Need Help?
<br>

- [Frequently Asked Questions](FAQ)
- [Known Issues](Known-Issues)
- [Reporting an Issue](Reporting-an-Issue)
- [Help & Support](Help-and-Support)
<br>

*Release notes describe the public B2C product behavior and user impact. Internal deployment logs and internal release notes are not published in this wiki.*
