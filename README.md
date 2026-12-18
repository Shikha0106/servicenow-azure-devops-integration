# servicenow-azure-devops-integration
A hands-on guide to bidirectional integration between ServiceNow and Azure DevOps using Getint.

## Overview
This repository documents a hands-on technical evaluation of 
bidirectional integration between ServiceNow ITSM and Microsoft 
Azure DevOps using Getint.

The objective is to explore how ITSM and development teams can 
collaborate across platforms without extensive custom development.

## Integration Architecture

```mermaid
flowchart LR
    SN[ServiceNow Incident] <--> GI[Getint]
    GI <--> ADO[Azure DevOps User Story]
```

## Prerequisites

- ServiceNow test instance
- Azure DevOps organization and project
- Getint account
- Appropriate authentication and access permissions

## Integration Configuration

1. Configure the ServiceNow connection in Getint.
2. Configure the Azure DevOps connection.
3. Select Incident and User Story as the record types.
4. Configure field mappings.
5. Define status mappings and synchronization directions.
6. Configure comments and attachment synchronization.
7. Test the integration using sample records.

## Field Mapping

| ServiceNow | Azure DevOps | Direction |
|---|---|---|
| Short Description | Title | Bidirectional |
| Description | Description | Bidirectional |
| Assigned To | Assigned To | Bidirectional |
| Priority | Priority | Bidirectional |
| State | State | Bidirectional |
| Comments | Comments | Bidirectional |
| Attachments | Attachments | Bidirectional |

## State Mapping

| ServiceNow | Azure DevOps |
|---|---|
| New | New |
| In Progress | Active |
| Resolved | Resolved |
| Closed | Closed |

State mappings should be adjusted according to the 
organization's process and mandatory field requirements.

## Testing Scenarios

- Automatic creation of corresponding records
- Description and title synchronization
- Assignment synchronization
- Priority updates
- State transitions
- Comment synchronization
- Attachment synchronization

## Technical Observations

### Rich-text formatting

Azure DevOps uses HTML-based formatting for descriptions.
HTML tags may appear as plain text in ServiceNow when 
formatting conversion is not configured.

### Priority calculation

ServiceNow typically calculates priority based on impact 
and urgency. Direct bidirectional priority mapping should 
therefore be evaluated carefully.

### Comment visibility

Public comments and internal work notes require careful 
configuration to prevent unintended information sharing.

### Mandatory fields

Resolution and closure transitions may require additional 
mandatory fields and platform-specific validation.

## Production Readiness Checklist

- [ ] Validate authentication and access permissions
- [ ] Review synchronization directions
- [ ] Confirm priority calculation rules
- [ ] Validate mandatory fields
- [ ] Review comment visibility
- [ ] Test error handling and recovery
- [ ] Review security and data privacy requirements
- [ ] Complete end-to-end testing

## Detailed Integration Guide

The complete walkthrough, including configuration screenshots,
testing scenarios and technical recommendations, is available
in my guest article published on the Getint blog:

[How to Integrate ServiceNow and Azure DevOps Using Getint: Expert Guide](https://www.getint.io/blog/servicenow-azure-devops-integration-getint)

## About the Author

Shikha Atoliya

Senior ServiceNow Technical Consultant with experience in
enterprise integrations, ITSM, workflow automation and
Azure DevOps.

## Disclosure

This technical evaluation was conducted as part of a paid
content collaboration with Getint.

The observations are based on test scenarios rather than
a production implementation. The views expressed are personal
and do not represent my employer.
