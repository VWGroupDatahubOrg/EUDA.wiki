# Vehicle Data Catalog

The Vehicle Data Catalog provides an interactive and developer-friendly way to explore the vehicle data points documented in the official Volkswagen Group EU Data Act Data Dictionary.

It is designed to make vehicle data documentation easier to search, explore and integrate into open-source applications.

## About the Vehicle Data Catalog

The Vehicle Data Catalog is an alternative presentation of the official Data Dictionary.

**It contains the same information as the Continuous Data Dictionary published on the Volkswagen Group EU Data Act website.**

The difference is how the information is made available:

- **Official Data Dictionary:** Published as a PDF document on the Volkswagen Group EU Data Act website.
- **Vehicle Data Catalog:** An interactive, searchable HTML catalog with an additional machine-readable JSON download.

The Vehicle Data Catalog does not introduce additional data points or extend the scope of available vehicle data.

Its purpose is to make the existing documentation more accessible and easier to use, particularly for developers and the open-source community.

## Continuous Vehicle Data Catalog

**Current version: 2.0.0**

The interactive catalog provides the following capabilities:

- **Search** for data points by name, identifier or description.
- **Filter** data points by Data Cluster.
- **Filter** by user configuration requirements.
- **View details** including descriptions, measurement units and technical data types.
- **Download the complete catalog as JSON** for automated processing and integration.

## Explore the Continuous Vehicle Data Catalog

**Current version: 2.0.0**

🔎 **https://vwgroupdatahuborg.github.io/EUDA/vehicle-data-catalog/continuous/**

Explore the documented Continuous Vehicle Data points using:

- Full-text search by data point name, identifier or description
- Filters for Data Clusters and user configuration requirements
- Detailed information about individual data points
- Machine-readable JSON download for developers and open-source integrations

The catalog contains the same information as the official Continuous Data Dictionary, presented in a more accessible and developer-friendly format.

In the meantime, the complete Continuous Data Dictionary remains available on the [official Volkswagen Group EU Data Act website](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html).

## Understanding Data Availability

The catalog documents potentially available vehicle data points.

**A data point listed in the catalog is not guaranteed to be available for every vehicle.**

Actual availability depends on factors such as:

- Vehicle brand, model and platform
- Vehicle equipment and software
- Activated connected services and licences
- Vehicle connectivity
- User configuration and applicable privacy settings

### User Configuration Requirements

The catalog distinguishes between:

- **Single-User Vehicle Only:** Data points subject to a single-user vehicle configuration requirement.
- **Independent of User Configuration:** Data points without this specific restriction.

Neither classification guarantees availability for every individual vehicle.

## Open-Source Integration

The Vehicle Data Catalog is particularly useful for developers building or maintaining integrations with Volkswagen Group vehicle data.

The machine-readable JSON format makes it easier to:

- Identify data points and their unique identifiers.
- Read descriptions, data types and measurement units.
- Explore Data Clusters.
- Process catalog information programmatically.
- Track changes between catalog versions.

The catalog describes vehicle data structures and availability conditions. It does not provide access to actual vehicle data.

## Catalog Versions

The Vehicle Data Catalog follows semantic versioning using the format `MAJOR.MINOR.PATCH`.

**Current version: 2.0.0**

Each published version represents a snapshot of the corresponding Continuous Data Dictionary.

The official Data Dictionary remains the reference for the documented vehicle data.

## Historical Vehicle Data

Historical Vehicle Data is currently documented exclusively through the official Data Dictionary PDF.

There is currently no separate interactive Vehicle Data Catalog for historical data.

Both Continuous and Historical Data Dictionaries are available on the official website:

[Volkswagen Group EU Data Act – Data Dictionary](https://eu-data-act.vwgroup-datahub.com/de/en/service/data-dictionary.html)