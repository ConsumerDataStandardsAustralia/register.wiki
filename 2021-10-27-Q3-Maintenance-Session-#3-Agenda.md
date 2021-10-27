
**Date and time:** 27/10/2021, 2:00pm - 3.00pm AEST

**Chair:**  Elizabeth Arnold

**Lead:** Ivan Hosgood


**CDR Register Design Reference:** https://cdr-register.github.io/register

**CTS Scenarios:** https://cdr-support.zendesk.com/hc/en-us/articles/900004178766-Updated-list-of-Scenarios

**Consumer Data Standards Maintenance:** https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues

**Consumer Data Standards Maintenance Iteration #9:** **Consumer Data Standards Maintenance:** https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues

## Agenda
* Introductions
* Changing of the Guard
* Goals
* Standards movement to CDS
* Outstanding Actions
* Upcoming Decision Proposals
* Issues for Discussion
* CTS Support
* Any other business


## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Changing of the guard
Ivan Hosgood and Elizabeth Arnold will be moving to the DSB

## Goals

Provide a forum to address design, documentation and support questions for Consumer Data Standards [Maintenance Iteration #9](https://github.com/ConsumerDataStandardsAustralia/standards/wiki/DSB-Maintenance-Iteration-9-agenda-&-minutes)

This session is the last Register and CTS design session. Future workshops will be arranged to align to discussions on dedicated topics such as decision proposals

Presentations or demonstrations will occur during the Thursday Implementation Working Group sessions

#### Communication options to raise issues / questions with the ACCC
| |  | 
|----|----|
| Zendesk | https://cdr-support.zendesk.com |
| Standards Maintenance | https://github.com/ConsumerDataStandardsAustralia/standards-maintenance |
| Email Direct | CDRTechnicalOperations@accc.gov.au |


## Standards movement to CDS
* Consumer Data Standards now incorporates the Register Standards


## Outstanding Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.33 | 12/05/21 | Collaborate on use cases for configuration changes in the ecosystem impacting consent. <br />Decision Proposal work to be scheduled for next quarter | To be transferred to DSB | IH
| CRTD.39 | 02/06/21 | ACCC to consider testing strategy improvements for the ecosystem | In Progress | IH
| CRTD.49 | 15/09/21 | Publish article JWKS in the Ecosystem | To be transferred to DSB| IH


## Closed Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.36 | 12/05/21 | Obtain feedback from techops on contacts ACCC engages for operational issues <br />https://cdr-support.zendesk.com/hc/en-us/articles/360004623095-ACCC-Communication-with-Participants| Complete | EA
| CRTD.40 | 02/06/21 | look at ways to improve documentation for test scenarios, test steps, and versions | Defer to techops| NM/MR
| CRTD.38 | 02/06/21 | Provide a sequence diagram to illustrate how client authentication will work between the Register and the DH Admin API using the two authentication mechanisms. To publish on Zendesk  | Complete - [Published](https://cdr-support.zendesk.com/hc/en-us/articles/4402358735503-CDR-Register-Client-Authentication) | IH
| CRTD.41 | 09/06/21 | Update certificate validation requirements on Support Portal to explicitly say that client organisational metadata does not need to be validated  | Complete | IH
| CRTD.27 | 10/02/21 | Provide guidance on the criteria to use when segregating endpoints between domains, meeting mTLS and TLS endpoint requirements <br /> Published at: https://cdr-support.zendesk.com/hc/en-us/articles/4403929644559-Data-Holder-Endpoint-Configuration-on-the-CDR-Register| Complete | IH
| CRTD.42 | 09/06/21 | Provide guidance on ACCC CA intermediate certificate presentation| Issue [#182](https://github.com/cdr-register/register/issues/182) raised. Will be worked through the decision proposal process | IH
| CRTD.43 | 07/07/21 | JWKS endpoint behaving differently in CTS and production| Raised internally | IH
| CRTD.44 | 07/07/21 | CTS expecting scopes relevant for majors to be present in non-major responses| Raised Internally | IH
| CRTD.45 | 21/07/21 | Look at how to decouple test cases so that participants can execute them in parallel | Raised Internally | IH
| CRTD.46 | 04/08/21 | Workarounds to complete CTS (ADR) | New / Raised Internally | IH
| CRTD.37 | 02/06/21 | ACCC to look at improvements to encourage participant solutions to be built with greater lead time prior to compliance dates | Covered in 39 | IH
| CRTD.47 | 18/08/21 | Improve accessibility to the CTS scenarios document | Complete | EA
| CRTD.32 | 21/04/21 | Define strategy for ecosystem to define JWKS key management best practice <br /> To be covered in the JWKS in ecosystem documentation | Closed | IH
| CRTD.48 | 15/09/21 | RegisterDataHolderAuth schema in GetDataHolderBrands descriptions to be clarified | Issue [#189](https://github.com/cdr-register/register/issues/189) raised <br /> Addressing in maintenance <br />iteration [#9](https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues) | IH


## Upcoming Decision Proposals
Focus on decision proposals will occur after merging of the standards

* Feedback 180: Signing/Encryption algorithm negotiation use cases need to be explicitly defined [#180](https://github.com/cdr-register/register/issues/180)
* PPID & Sector_Identifier_Uri further work: [#183](https://github.com/cdr-register/register/issues/183)
* Intermediate ACCC CA certificate presentation guidance required [#182](https://github.com/cdr-register/register/issues/182)
* Use cases for configuration changes in the ecosystem

## Issues for Discussion
* ID Token fields - refresh_token_expires_at expected as part of the id_token
* UserInfo endpoint exposing CDR Data

## CTS Support
Open forum to discuss CTS related issues

## Any other business