---
name: rap-read-only-api
description: This document defines how to implement a RAP Read-Only API. Use when requested to generate a SAP RAP application with read-only capabilities for API use. Do not use when creating a SAP RAP read-only application for Fiori/UI use.
---

# RAP Read-Only API Implementation

## Overview

This skill helps me to implement a RAP Read-Only API, ensuring that the generated SAP RAP application has read-only capabilities.

## Instructions
- Do not use MCP RAP generator for this Read-Only API, as it requires Behavior Definition (BDEF) and Behavior class that are not required in this case.
- Confirm with the user if he/she prefer to create a SAP RAP Business Object or expose a CDS View.
  - If the user prefer to create a SAP RAP Business Object:
    - Create required CDS Basic Views: (`ZR_<root_entity>`, `ZR_<ChildEntity_1>`, `ZR_<ChildEntity_2>`,...). At least one Basic View is required for the root entity, and additional Basic Views can be created for child entities as needed.
    - Create CDS Projection Views (`ZC_<entity>`) based on the Basic Views. Ensure that root entity is included in the Projection Views, and child entities are included as needed.
  - If the user prefer to expose a CDS View:
    - If the user ask to expose a database table, create a CDS Interface View (`ZI_<entity>`) based on the database table. If the user ask to expose a CDS View, consider this as the Interface View.
    - Create CDS Consumption Views (`ZC_<entity>`) based on the Interface View. 
- In the consumption/projection views (`ZC_<entity>`), do not include any @UI annotations or create metadata extensions for @UI annotations, as this is a read-only API.
- As a default, create Service Definition (`ZAPI_<service>`) exposing Projection/Consumption Views (`ZC_<entity>`), unless the user indicates that he/she prefer to reuse an existing Service Definition.
- If you create a service definition, create a Service Binding (`ZSB_<service>`) for the Service Definition.

