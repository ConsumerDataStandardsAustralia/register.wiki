
**Date and time:** 31/03/2021, 10am - 11.00pm AEST (11am - 12.00pm AEDT)

**Chair:**  Elizabeth Arnold

**Lead:** Ivan Hosgood


**Documentation Maintenance Iteration #2 project board:** https://github.com/cdr-register/register/projects/9

**Design Maintenance Iteration #1 project board:** https://github.com/cdr-register/register/projects/10

**CDR Register Design Reference Current V1.3.0:** https://cdr-register.github.io/register

**CDR Register Design V1.4.0-DRAFT:** https://cdr-register.github.io/register-staging


## Agenda
* Introductions
* Iteration Schedule
* Design Release Process
* Upcoming Documentation
* Outstanding Actions
* Issues for Consultation
* Other Issues For Discussion
* Retrospective
* Any other business


## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting

Due to the Easter break, the session scheduled for the 7th April has been cancelled.

## Iteration Schedule
We ave entering the 1st week of the final phase of the iteration

| Phase | Period | Est Start Date | Details
| ------------- | ------------- |------------- |------------- |
| Backlog Grooming | 2 weeks | 18/01/21 | Collate candidate items and target those for analysis
| Analysis Review and Consultation | ~~6 weeks~~ <br/> 7 weeks | 01/02/21 | Consult on the resolution for each issue and target timeframe for all participants
| Publishing of documentation, Update Summary and Retrospective | 2 weeks | ~~15/03/21~~ 22/03/21 | Approval and publishing of documentation updates, Obtain feedback for next iteration


## Design Release Process
- [V1.4.0-DRAFT](https://cdr-register.github.io/register-staging) has been published. This will be updated over the next week and then locked down for approval
- V1.4.0 will go through the standard ACCC release management processes


## Upcoming Documentation
- SSA Scopes and transition
- White-labels in the CDR Register
- sector_identifier_uri and the Pairwise Pseudonymous Identifier
- JWKS endpoints in the ecosystem


## Outstanding Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.25 | 10/02/21 | OpenID scopes handling during transition. Please refer to issue [#165](https://github.com/cdr-register/register/issues/165) <br /> CDR Support article will be authored covering this scenario | In Progress | IH
| CRTD.27 | 10/02/21 | Provide guidance on the criteria to use when segregating endpoints between domains, meeting mTLS and TLS endpoint requirements | In Progress | IH
| CRTD.28 | 10/03/21 | Provide guidance on Brands and white labels usage within the CDR Register. <br /> - Brands article published on this topic: https://cdr-support.zendesk.com/hc/en-us/articles/900005881263-Brands-in-the-Consumer-Data-Right-Ecosystem | Complete | IH
| CRTD.29 | 10/03/21 | Provide guidance on `sector_identifier_uri` requirements, usage and impacts | New | IH

	
## Closed Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.02 | 04/11/20 | Check standards to determine whether get metrics specifies midnight and time zones to clarify Manoj’s question on how data required in GetMetrics schema is calculated in time for ACCCs daily call. | Complete | MV
| CRTD.05 | 04/11/20 | Ensure response to GetMetrics time zone questions is covered off in all forums. Need to check that Zendesk response matches response provided by ACCC | Complete | IH
| CRTD.06 | 04/11/20 | Respond on GitHub issue #298 - Reporting invocations and rejections in Get Metrics | Complete | MV & IH
| CRTD.07 | 04/11/20 | Follow up on availability of get metrics calls in CTS | Complete | EA
| CRTD.09 | 04/11/20 | Raise issue of unmeasurable latency with C&E. Latency between client and server is outside of your control, and if that is part of the NFR calculation, then you won’t be able to as you won’t have the data points. | Complete | IH
| CRTD.11 | 04/11/20 | Raise to DSB - should date, time, (timezone) of request be in the payload response? | Complete | MV
| CRTD.13 | 11/11/20 | Does #53 warrant a July release timeframe. | Complete | IH
| CRTD.14 | 11/11/20 | Send email around regarding the way the invite is set up, seeking advice on the preferred action to take	| Complete | EA
| CRTD.16 | 18/11/20 | Issue #139 – Add comment to state ACCC position | Complete | IH
| CRTD.19 | 25/11/20 | Identify technical constraint for maximum field length for Software Product Description | Moved to Backlog | IH
| CRTD.01 | 04/11/20 | Knowledge article on Getmetrics time zone data collection | Complete | IH
| CRTD.03 | 04/11/20 | Interpretation of trend and use cases then for ACCC to draft knowledge article | Complete  | IH
| CRTD.04 | 04/11/20 | GitHub issue #154 - Accuracy requirement wrt Getmetrics – take to C&E | Complete  | IH
| CRTD.08 | 04/11/20 | Advise on whether non-major banks can go live with V2 of GetMetrics instead of V1 for one month | Complete | MV & IH
| CRTD.10 | 04/11/20 | Raise issue of significant outlier performance with C&E | Complete | IH
| CRTD.12 | 11/11/20 | Create ticket: Outline a kind of generic SSA strategy to how we manage change – Created post #161 | Complete | IH
| CRTD.15 | 18/11/20 | CDS Issue #298: raise outage timeframe for resolution to C&E. Is it 24 hours or next business day? | Complete | IH
| CRTD.19 | 20/01/21 | Specify how GetMetrics are to published across whitelabels - Highlighted in issue #124  | Complete | IH
| CRTD.18 | 18/11/20 | Will decommissioned software products / data recipient information be included in the endpoint for historical reference purposes?. Captured in Issue 164 | [Refer to 164](https://github.com/cdr-register/register/issues/164)| HC
| CRTD.20 | 20/01/21 | Specify how PRD is conveyed across multiple brands - Raised as issue #162  | [Refer to 162](https://github.com/cdr-register/register/issues/162)| IH
| CRTD.21 | 20/01/21 | Specify how retail vs business could be split across brands - Raised as issue #163  | [Refer to 163](https://github.com/cdr-register/register/issues/163) | IH
| CRTD.22 | 03/02/21 | Where do we get JWKS endpoints for SSA signature validation. They are not published. Refer to issue [#110](https://github.com/cdr-register/register/issues/110) where improvements to the design are captured | [Refer to 110](https://github.com/cdr-register/register/issues/110) | IH
| CRTD.17 | 18/11/20 | - Issue [#82](https://github.com/cdr-register/register/issues/82) – Benefit from planning a workshop on this issue in the new year. <br /> - Standards Maintenance Issue [#367]( https://github.com/ConsumerDataStandardsAustralia/standards-maintenance/issues/367) raised for DSB to drive as part of Standards Maintenance Iteration #6 | Complete | IH
| CRTD.23 | 03/02/21 | Specify boundaries on issues which relate to DSB so the same analysis isn't occurring in two different sessions | Complete | IH
| CRTD.24 | 10/02/21 | Documentation can be enhanced to specify SSA signature checks using different JWKS endpoints to issued tokens. <br /> Please refer to issue [#167](https://github.com/cdr-register/register/issues/167) | Complete | IH
| CRTD.26 | 10/02/21 | Legal entity id and name values returned in a response. Please refer to issue [#166](https://github.com/cdr-register/register/issues/166) <br /> Documentation improvement identified and scheduled | Complete | IH


## Issues for Consultation

### Design Iteration #1
| Issue # | Title | Status | Notes
| ------------- | ------------- |------------- |------------- |
| [139](https://github.com/cdr-register/register/issues/139) | Client Authentication Data Holder APIs called by the Register | Awaiting approval | - DSB has included this in their 6th maintenance iteration <br/> - DSB has publish a draft proposed solution on their staging repo. <br/>- Reference to DSB client authentication provided in design documentation
| [153](https://github.com/cdr-register/register/issues/153) | Request for Feedback: JWKS Key Management | Awaiting approval | - Security review complete. Upper bound of 15 mins defined requesting this to be configurable. <br /> - Path to move from optional to mandatory to be defined in a future iteration.
| [122](https://github.com/cdr-register/register/issues/122)| Standardise API payloads as per the CDS requirements | Postponed | - Further work outstanding to define the versioning model. <br /> - Draft payload standard to be published for feedback <br />- Versioning strategy will be published this week <br />- Due to the risk of introducing a significant payload change, we will be aligning this change with other API structural changes. These are anticipated to occur prior to the introduction to energy. </br >- Draft payload standard published for review but issue will be addressed in a future iteration
| [142](https://github.com/cdr-register/register/issues/142) | SSAs will not be issued if mandatory fields are not populated. 422 error to be returned to ADR | Awaiting approval | - Error scenarios currently catered for have been documented in the issue <br />Swagger updates to be published this week
| [163](https://github.com/cdr-register/register/issues/163) | Clarification required on brand usage for retail vs business products | Complete | - Retail and Business can be split as two entries in the CDR Register. Issue [#168](https://github.com/cdr-register/register/issues/168) raised to track other scenarios <br />- CDR Support article on brands published to support this issue: https://cdr-support.zendesk.com/hc/en-us/articles/900005881263-Brands-in-the-Consumer-Data-Right-Ecosystem|
| [133](https://github.com/cdr-register/register/issues/133) | The x-v request headers appear to not have the right description | Awaiting approval | - Transition path to mandatory x-v headers and x-min-v support currently being defined <br />- Current state will be defined this iteration. Future state will be aligned to issue [#122](https://github.com/cdr-register/register/issues/122)|
| [113](https://github.com/cdr-register/register/issues/113) | Feedback 113: Requirements for OCSP stapling and caching | Complete | Guidance document ready to be published on the support portal and linked from the certificate management section |
| [160](https://github.com/cdr-register/register/issues/160)| Update swagger and SSA definitions to include maximum string lengths | Postponed| - Intent is to update the swagger and SSA definitions to explicitly define maximum string length for all fields. <br />- Anticipate excluding this from this iteration|
| [164](https://github.com/cdr-register/register/issues/164)| How register entities are archived needs to be specified | Awaiting approval | - Currently proposing a new archive state with a transition occurring after 2 years <br /> - API definition to filter out archived data and provide means of retrieving archived data are currently being fleshed out <br /> - Impact to business rules and API definition to be published prior to next week|
| [138](https://github.com/cdr-register/register/issues/138)| Request to add Data Quality Email to RegisterDataHolderBrand | Complete | - Jira is the primary incident management and therefore data quality mechanism used by tech ops. Further analysis pending for vendor use cases <br />- Impact to business rules to be published prior to next week |
| [161](https://github.com/cdr-register/register/issues/161) | Specify SSA Change Management Process | Awaiting approval | - Formalising process used for July 2021 changes </br>- Process currently open for feedback|


### Documentation Iteration #2
| Issue # | Title | Status | Notes
| ------------- | ------------- |------------- |------------- |
| [158](https://github.com/cdr-register/register/issues/158) | Documentation Improvement: Entity model should reflect GetMetrics collection per Brand | In Progress| 
| [150](https://github.com/cdr-register/register/issues/150) | legalEntityId and dataRecipientId are the same | Awaiting approval | 
| [110](https://github.com/cdr-register/register/issues/110) | Register Swagger definition would benefit from documenting the infosec endpoints | In Progress | Have documented exposed production endpoints on the CDR Register. Swagger definitions will be published for these endpoints
| [156](https://github.com/cdr-register/register/issues/156) | Improve documentation for DH to ADR calls | In Progress | 
| [166](https://github.com/cdr-register/register/issues/166) | Can registrations be updated using fields returned on the public Register APIs? | Awaiting approval | Position documented in issue awaiting feedback
| [167](https://github.com/cdr-register/register/issues/167) | Improve documentation to specify which JWKS endpoints are used during Registration Flows | In Progress | 
| [161](https://github.com/cdr-register/register/issues/161) | SSA Change Management | Awaiting approval | 


## Other Issues For Discussion

## Retrospective
* Design process
* Cadence
* Value as open forum
* Overlap with Thursday Implementation meeting

## Any other business