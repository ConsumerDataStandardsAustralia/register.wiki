
**Date and time:** 23/06/2021, 11am - 12.00pm AEST

**Chair:**  Elizabeth Arnold

**Lead:** Ivan Hosgood


**Design Maintenance Iteration #2 project board:** https://github.com/cdr-register/register/projects/11

**CDR Register Design Reference:** https://cdr-register.github.io/register


## Agenda
* Introductions
* Goals
* Upcoming Documentation
* Outstanding Actions
* Issues for Discussion
* CTS Support
* Any other business


## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

## Goals
Provide a forum to address design, documentation and support questions to assist with meeting July 2021 obligations

## Upcoming Documentation
- Client Authentication CDR Register -> Data Holders: https://cdr-support.zendesk.com/hc/en-us/articles/4402358735503-CDR-Register-Client-Authentication
- JWKS endpoints in the ecosystem


## Outstanding Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.27 | 10/02/21 | Provide guidance on the criteria to use when segregating endpoints between domains, meeting mTLS and TLS endpoint requirements | In Progress - on hold | IH
| CRTD.32 | 21/04/21 | Define strategy for ecosystem to define JWKS key management best practice | In Progress - on hold | IH
| CRTD.33 | 12/05/21 | Collaborate on use cases for configuration changes in the ecosystem impacting consent | In Progress | IH
| CRTD.37 | 02/06/21 | ACCC to look at improvements to encourage participant solutions to be built with greater lead time prior to compliance dates | New | IH
| CRTD.39 | 02/06/21 | ACCC to consider testing strategy improvements for the ecosystem | New | IH
| CRTD.42 | 09/06/21 | Provide guidance on ACCC CA intermediate certificate presentation| In Progress <br />Issue [#182](https://github.com/cdr-register/register/issues/182) raised | IH

## Closed Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.36 | 12/05/21 | Obtain feedback from techops on contacts ACCC engages for operational issues <br />https://cdr-support.zendesk.com/hc/en-us/articles/360004623095-ACCC-Communication-with-Participants| Complete | EA
| CRTD.40 | 02/06/21 | look at ways to improve documentation for test scenarios, test steps, and versions | Defer to techops| NM/MR
| CRTD.38 | 02/06/21 | Provide a sequence diagram to illustrate how client authentication will work between the Register and the DH Admin API using the two authentication mechanisms. To publish on Zendesk  | Complete - [Published](https://cdr-support.zendesk.com/hc/en-us/articles/4402358735503-CDR-Register-Client-Authentication) | IH
| CRTD.41 | 09/06/21 | Update certificate validation requirements on Support Portal to explicitly say that client organisational metadata does not need to be validated  | Complete | IH


## Issues for Discussion
* Feedback 180: Signing/Encryption algorithm negotiation use cases need to be explicitly defined [#180](https://github.com/cdr-register/register/issues/180)
* Intermediate ACCC CA certificate presentation guidance required [#182](https://github.com/cdr-register/register/issues/182)
* PPID & Sector_Identifier_Uri further work
* CTS Testing and Change management requirements within the ecosystem


## CTS Support
Open forum to discuss CTS related issues


## Any other business