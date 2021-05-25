
**Date and time:** 26/05/2021, 11am - 12.00pm AEST

**Chair:**  Elizabeth Arnold

**Lead:** Ivan Hosgood


**Design Maintenance Iteration #2 project board:** https://github.com/cdr-register/register/projects/11

**CDR Register Design Reference:** https://cdr-register.github.io/register


## Agenda
* Introductions
* Iteration Schedule
* Upcoming Documentation
* Outstanding Actions
* Issues for Consultation
* CTS Support
* Issues For Discussion
* Any other business


## Introductions
* Allow for participants to join
* Housekeeping
* Overview, purpose and intended outcomes of the meeting


## Iteration Schedule
Only urgent updates will be handled in this design iteration so no formal schedule to be defined


## Upcoming Documentation
- V1.5.0 of the Register Design - Published
- Change Management requirements for V1.5.0 including new fields and SSA Scopes
- JWKS endpoints in the ecosystem


## Outstanding Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.25 | 10/02/21 | OpenID scopes handling during transition. Please refer to issue [#165](https://github.com/cdr-register/register/issues/165) <br /> CDR Support article will be authored covering this scenario <br />Comms will go out this week | Under Review | IH
| CRTD.27 | 10/02/21 | Provide guidance on the criteria to use when segregating endpoints between domains, meeting mTLS and TLS endpoint requirements | In Progress - on hold | IH
| CRTD.32 | 21/04/21 | Define strategy for ecosystem to define JWKS key management best practice | In Progress | IH
| CRTD.33 | 12/05/21 | Collaborate on use cases for configuration changes in the ecosystem impacting consent | New | IH
| CRTD.36 | 12/05/21 | Obtain feedback from techops on contacts ACCC engages for operational issues | In Progress | EA
| CRTD.37 | 19/05/21 | Provide guidance on V1.5.0 change management | New | IH


## Closed Actions this Iteration

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.28 | 10/03/21 | Provide guidance on Brands and white labels usage within the CDR Register. <br /> - Brands article published on this topic: https://cdr-support.zendesk.com/hc/en-us/articles/900005881263-Brands-in-the-Consumer-Data-Right-Ecosystem <br /> - White label article published: https://cdr-support.zendesk.com/hc/en-us/articles/900003938166-White-Labelled-brands-in-the-CDR | Complete | IH
| CRTD.31 | 14/04/21 | Provide guidance with DSB on JWKS best practice strategies | Complete | IH
| CRTD.29 | 10/03/21 | Provide guidance on `sector_identifier_uri` requirements, usage and impacts <br /> https://cdr-support.zendesk.com/hc/en-us/articles/360004324176-Data-Holder-sector-identifier-uri-Support | Complete | IH
| CRTD.30 | 31/03/21 | Provide guidance with DSB on calculation methodologies for GetMetrics | Complete | IH
| CRTD.34 | 12/05/21 | Raise a GitHub issue to indicate there is a deficiency in the design on legal entity name and ID being immutable | Complete [178](https://github.com/cdr-register/register/issues/178)| IH
| CRTD.35 | 12/05/21 | Update the Zendesk article on legal entity name and ID to include a note at the end saying that the position on the immutability of these fields may change in the future as we look at brand portability within the regime. | Complete | IH

## Issues for Consultation

### Design Iteration #2

| Issue # | Title | Status | Notes
| ------------- | ------------- |------------- |------------- |
|[169](https://github.com/cdr-register/register/issues/169)| CDR Register OpenID Configuration does not specify token signing algorithm support | Deferred | - Changes are not anticipated to impact participants. <br />- Delivery not planned to align to July schedule|
|[171](https://github.com/cdr-register/register/issues/171)| Deprecation of `brand_id` in authentication with CDR Register needs to be defined | Deferred | - Brand_ID scheduled for deprecation. Schedule and transition to be defined but this is not an imminent problem. <br />- Deprecation schedule will be defined in next iteration|
|[170](https://github.com/cdr-register/register/issues/170)| Documentation improvement: Clarify `sector_identifier_uri` handling by data holders | Complete | - CDR Supportarticle published and references to be updated in the register design <br/>- Sector Identifier section updated to reference section 8 of OIDC and references to published CDR Support article |
|[172](https://github.com/cdr-register/register/issues/172)| V1.3.0 DCR introduced fields are not reflected in the swagger definition | Complete | - Urgent change in-flight. Will add fields to the response schema as optional. <br />- Impact assessment complete. <br />- `sector_identifier_uri` `legal_entity_id` and `legal_entity_name` have been published as optional return fields for registration requests |
|[84](https://github.com/cdr-register/register/issues/84)| RegistrationProperties states required `software_roles` property missing in definition | Complete | - Urgent change in-flight. Will add fields to the response schema. <br />- Current position is we will add this as an optional field, defined as a string. Data holders will need to ensure their solution aligns. <br />- `software_roles` has now been defined as an optional return field. This should have no impact to data holders who have not chosen to persist this value.|
|[173](https://github.com/cdr-register/register/issues/173)| SSA Definition does not include the `profile` scope | Complete | - Urgent change in-flight. SSA will be updates to include this scope. <br />- Expectation is that data holders should be able to handle the profile scope in the SSA once added. <br />- CTS can be used to validate this functionality. <br />- Current position has been published. <br />- The profile scope will now be added to the SSA and data holders are expected to handle this change |
|[79](https://github.com/cdr-register/register/issues/79)| RegistrationProperties `request_object_signing_alg` is optional? | Complete | - Urgent change in-flight. Current thinking is that the `request_object_signing_alg` is required to align to the CDS and regardless of whether it is populated in the registration request, it still needs to be used. <br />- All ADRs are providing this field as part of their registration request so it is expected that data holders align. <br />- Further analysis is still pending on whether to align this field to the `id_token_signed_response_alg`, whether it should be mandatory and what CTS coverage is required for the July release. <br />- Analysis was completed with the following position published: <br />- `request_object_signing_alg` is a mandatory response value in Registration POST and PUT flows.<br />- `request_object_signing_alg` still remains optional in the Registration Request using JWT.<br />- If an ADR does not choose to use this field in their requests, the data holder would be expected to set an appropriate default value and return this in the response as request object signing is integral to the CDS.|
|[177](https://github.com/cdr-register/register/issues/177)| Update references to Rules in Incident Management section | Complete | - Documentation 
 update renames section to **Refusal to Disclose** and the rules references updated|
|[176](https://github.com/cdr-register/register/issues/176)| Correct PPID typo in Sector Identifiers section | Complete | - Documentation updated |

## CTS Support
Open forum to discuss CTS related issues

## Other Issues For Discussion
Impact assessment for currently identified issues in the CDR Register Design


## Any other business