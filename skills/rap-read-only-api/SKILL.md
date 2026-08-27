---
name: rap-read-only-api
description: This document defines how to implement a RAP Read-Only API. Use when requested to generate a SAP RAP application with read-only capabilities
---

# RAP Read-Only API Implementation

## Overview

This skill helps me to implement a RAP Read-Only API, ensuring that the generated SAP RAP application has read-only capabilities.

## Instructions
- Do not use MCP RAP generator for this Read-Only API, as it requires Behavior Definition (BDEF) and Behavior class that are not required in this case.
- Create required CDS Interface Views: (`ZR_<root_entitiy>`, `ZR_<ChildEntity_1>`, `ZR_<ChildEntity_2>`,...). At least one Interface View is required for the root entity, and additional Interface Views can be created for child entities as needed.
- Create CDS Projection Views (ZP_<entity>) based on the Interface Views. Do not include @UI annotations in the Projection View or create metadata extensions for it, as this is a read-only API.
- Create Service Definition (ZAPI_<service>) exposing Projection Views.
- Create Service Binding (ZSB_<service>) for the Service Definition.

