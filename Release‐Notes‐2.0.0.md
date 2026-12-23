# EU Data Act B2C – Release 2.0.0

**Product Name:** EU Data Act B2C  
**Version:** 2.0.0  
**Previous version:** 1.0.0  
**Release date:** 14 December 2026  
**Release type:** Major

## Summary

Version 2.0.0 introduces two changes to the EU Data Act B2C product:

- Increased availability of continuous data under specific conditions.
- A breaking change related to the Identity Kit (IDK) that may require changes to existing integrations.

Please review the information below and the required actions.

## 1. Increased Availability of Continuous Data

### What's changing?

- Starting with version 2.0.0 on 14 December 2026, an increased amount of continuous data is available.
- The additional data is identified in the [Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html) with the availability condition **"Single-user vehicle."**
- Data marked with this condition is available only when:
  - One main user is registered for the vehicle; and
  - No additional users are registered for the vehicle.

### Impact

- The increased data availability is not automatically applied to existing subscriptions.
- Users who meet the **"Single-user vehicle"** condition and want to access the additional continuous data need to replace their existing subscription with a new subscription.
- Creating a new subscription alone does not guarantee access to the additional data. The vehicle must also meet the **"Single-user vehicle"** condition.

### Action required

To access the increased amount of continuous data:

1. Make sure there is only one main user and no additional registered users for the vehicle.
2. End your existing subscription.
3. Create a new subscription.
4. Refer to the [Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html) for details on the available data.

### Vehicle Data Catalog

The [Vehicle Data Catalog](Vehicle-Data-Catalog) provides an additional, developer-friendly way to explore the available continuous vehicle data points.

It presents the same continuous data information as the official Data Dictionary in an interactive and machine-readable format, making it easier to search, filter and integrate vehicle data into applications.

The catalog is particularly useful for developers and users of open-source integrations.

**Please note:** The Vehicle Data Catalog is an alternative presentation of the continuous data information. The official Data Dictionary remains the authoritative reference for vehicle data availability.

## 2. Identity Kit (IDK) Breaking Change

### What's changing?

Version 2.0.0 introduces changes to the Identity Kit (IDK) that affect the authentication process used by existing open-source integrations.

### Impact

Existing open-source integrations that depend on the previous authentication behavior may no longer work as expected after the release of version 2.0.0 on 14 December 2026.

### Action required

If you are using an open-source integration with EU Data Act B2C, please be aware that adjustments to your integration may be required.

## Compatibility

- **Breaking change:** Yes
- **Affected versions:** 1.0.0
- **Migration required:** Yes

## Additional Information

- **Data Dictionary:** [Official Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html)
- **Vehicle Data Catalog:** [Explore the Vehicle Data Catalog](Vehicle-Data-Catalog)
- **Breaking changes:** [Breaking Changes & Deprecations](Breaking-Changes-and-Deprecations)

## Support

For questions or technical issues, please contact **[euda-support@cariad.technology](mailto:euda-support@cariad.technology)**.

