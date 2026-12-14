# HelloID-Conn-Prov-Target-HR2Day

> [!IMPORTANT]
> This repository contains the connector and configuration code only. The implementer is responsible to acquire the connection details such as ClientID, ClientSecret, BaseUrl, etc. You might even need to sign a contract or agreement with the supplier before implementing this connector. Please contact the client's application manager to coordinate the connector requirements.

<p align="center">
  <img src="https://raw.githubusercontent.com/Tools4everBV/HelloID-Conn-Prov-Target-HR2Day/refs/heads/main/Logo.png">
</p>

## Table of contents

- [HelloID-Conn-Prov-Target-HR2Day](#helloid-conn-prov-target-hr2day)
  - [Table of contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Supported features](#supported-features)
  - [Getting started](#getting-started)
    - [HelloID Icon URL](#helloid-icon-url)
    - [Requirements](#requirements)
    - [Connection settings](#connection-settings)
    - [Correlation configuration](#correlation-configuration)
    - [Field mapping](#field-mapping)
    - [Account Reference](#account-reference)
  - [Remarks](#remarks)
    - [No account creation](#no-account-creation)
    - [Correlation on HR2Day ID](#correlation-on-hr2day-id)
  - [Development resources](#development-resources)
    - [API endpoints](#api-endpoints)
    - [API documentation](#api-documentation)
  - [Getting help](#getting-help)
  - [HelloID docs](#helloid-docs)

## Introduction

_HelloID-Conn-Prov-Target-HR2Day_ is a _target_ connector. _HR2Day_ is an HR system that provides a set of REST APIs that allow you to programmatically interact with its data. This connector writes the work email address of an employee back to HR2Day.

## Supported features

The following features are available:

| Feature                                   | Supported | Actions                  | Remarks                                                  |
| ----------------------------------------- | --------- | ------------------------ | -------------------------------------------------------- |
| **Account Lifecycle**                     | ✅         | Create, Update, Delete   | Create only correlates. Delete clears the email address. |
| **Permissions**                           | ❌         | -                        |                                                          |
| **Resources**                             | ❌         | -                        |                                                          |
| **Entitlement Import: Accounts**          | ❌         | -                        |                                                          |
| **Entitlement Import: Permissions**       | ❌         | -                        |                                                          |
| **Governance Reconciliation Resolutions** | ❌         | -                        |                                                          |

## Getting started

### HelloID Icon URL
URL of the icon used for the HelloID Provisioning target system.
```
https://raw.githubusercontent.com/Tools4everBV/HelloID-Conn-Prov-Target-HR2Day/refs/heads/main/Icon.png
```

### Requirements

- **API credentials**:<br>
  A ClientID, ClientSecret and RequesterId, provided by HR2Day.
- **HR2Day ID in the source system**:<br>
  The HR2Day ID of the employee must be available as a custom field on the HelloID person (for example `HR2dayId`). See [Correlation on HR2Day ID](#correlation-on-hr2day-id).

### Connection settings

The following settings are required to connect to the API.

| Setting      | Description                                                                              | Mandatory |
| ------------ | ---------------------------------------------------------------------------------------- | --------- |
| BaseUrl      | The URL to the API, for example `https://hr2day-<customercode>.my.salesforce.com`        | Yes       |
| ClientID     | The ClientID to connect to the API. This will be provided by HR2Day                      | Yes       |
| ClientSecret | The ClientSecret to connect to the API. This will be provided by HR2Day                  | Yes       |
| RequesterId  | The name of the 'requester' used in updating the users. This will be provided by HR2Day  | Yes       |

### Correlation configuration

The correlation configuration is used to specify which properties will be used to match an existing account within _HR2Day_ to a person in _HelloID_.

| Setting                   | Value                                  |
| ------------------------- | -------------------------------------- |
| Enable correlation        | `True`                                 |
| Person correlation field  | `PersonContext.Person.Custom.HR2dayId` |
| Account correlation field | `IDS`                                  |

> [!TIP]
> _For more information on correlation, please refer to our correlation [documentation](https://docs.helloid.com/en/provisioning/target-systems/powershell-v2-target-systems/correlation.html) pages_.

### Field mapping

The field mapping can be imported by using the [_fieldmapping.json_](./fieldmapping.json) file.

### Account Reference

The account reference is populated with the HR2Day ID (`IDS`) of the employee.

## Remarks

### No account creation
- **Correlate only**: The connector does not create employees in HR2Day. The create action only correlates an existing employee. If no employee is found, the create action fails.
- **Delete**: The delete action does not remove the employee. It clears the work email address (`hr2d__EmailWork__c`) in HR2Day.

### Correlation on HR2Day ID
- **HR2Day ID is not the employee number**: The account correlation field `IDS` is the internal HR2Day ID of the employee. Correlation on the employee number is not possible.<br>
  Add the HR2Day ID as a custom field (for example `HR2dayId`) to the person import mapping of the source system, and use this custom field as the person correlation field.

## Development resources

### API endpoints

The following endpoints are used by the connector

| Endpoint                         | HTTP Method | Description                                |
| -------------------------------- | ----------- | ------------------------------------------ |
| /services/oauth2/token           | POST        | Retrieve an access token                   |
| /services/apexrest/hr2d/employee | GET, PUT    | Retrieve and update employee information   |

### API documentation

The HR2Day API documentation can be found at: https://hr2day-6087.my.site.com/hr2daydeveloper/s/

## Getting help

> [!TIP]
> _For more information on how to configure a HelloID PowerShell connector, please refer to our [documentation](https://docs.helloid.com/en/provisioning/target-systems/powershell-v2-target-systems.html) pages_.

## HelloID docs

The official HelloID documentation can be found at: https://docs.helloid.com/
