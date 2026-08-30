# Requirements & Process Analysis

## Overview

This stage focused on understanding the existing operational process, identifying stakeholder needs, and translating business problems into clear and testable requirements.

The analysis provided the foundation for designing the improved future-state process and automation solution.

## Stakeholder Analysis

Key stakeholders considered in the process included:

- Operations users who handle and process requests
- Operations managers responsible for performance and SLA management
- Approvers responsible for reviewing and authorizing requests
- Technology teams supporting systems and automation
- Business stakeholders responsible for operational outcomes

Stakeholder needs and responsibilities were considered when defining requirements and designing the future-state process.

## Requirements

The requirements were developed around the main business needs identified during the process analysis.

Key requirements included:

- Standardized request intake
- Mandatory data validation
- Clear approval routing
- Defined business rules
- Automated processing for eligible requests
- Exception handling for non-standard cases
- Operational KPI reporting
- Auditability and process controls

Requirements were documented so that they could be traced through the solution design and validated during UAT.

## User Stories

User stories were used to represent requirements from the perspective of the users interacting with the process.

Example:

> As an operations user, I want requests to be automatically validated so that incomplete or incorrect requests can be identified before processing.

Acceptance criteria were defined to establish clear expectations for when a requirement could be considered complete.

## Current State (AS-IS)

The current process relies heavily on manual activities.

A typical request moves through:

**Request Intake → Validation → Approval → Processing → Reconciliation → Closure**

Several activities involve manual data entry, email communication, spreadsheet tracking, and handoffs between users.

## Key Pain Points

The AS-IS analysis identified several areas for improvement:

- Manual request entry
- Repeated data entry
- Multiple process handoffs
- Sequential approval activities
- Manual reconciliation
- Limited exception visibility
- Spreadsheet-based tracking
- Retrospective reporting
- Risk of errors and rework

These issues contribute to increased processing effort and make it more difficult to monitor operational performance.

## Gap Analysis

The gap analysis compared the current process with the desired operating model.

| Current State | Identified Gap | Improvement Opportunity |
|---|---|---|
| Email-based intake | Unstructured information | Standardized digital intake |
| Manual validation | Errors identified later | Automated validation |
| Manual approvals | Processing delays | Rules-based routing |
| Spreadsheet tracking | Limited visibility | Centralized tracking |
| Manual reconciliation | High effort | Automated reconciliation |
| Retrospective reporting | Limited real-time insight | KPI dashboard |
| Manual exception handling | Inconsistent follow-up | Dedicated exception workflow |

## Analysis Outcome

The requirements and process analysis established the key areas that needed to be addressed in the future state.

The main opportunities were to **standardize the process, reduce manual activities, introduce rules-based automation, improve exception management, and provide better operational visibility through reporting**.

These findings were used as the basis for the future-state process and automation design.