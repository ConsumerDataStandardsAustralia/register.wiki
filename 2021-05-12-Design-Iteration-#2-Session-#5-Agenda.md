
**Date and time:** 12/05/2021, 11am - 12.00pm AEST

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
- V1.4.1 of the Register Design
- SSA Scopes and transition
- sector_identifier_uri and the Pairwise Pseudonymous Identifier
- JWKS endpoints in the ecosystem


## Outstanding Actions

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.25 | 10/02/21 | OpenID scopes handling during transition. Please refer to issue [#165](https://github.com/cdr-register/register/issues/165) <br /> CDR Support article will be authored covering this scenario | Under Review | IH
| CRTD.27 | 10/02/21 | Provide guidance on the criteria to use when segregating endpoints between domains, meeting mTLS and TLS endpoint requirements | In Progress | IH
| CRTD.29 | 10/03/21 | Provide guidance on `sector_identifier_uri` requirements, usage and impacts <br /> https://cdr-support.zendesk.com/hc/en-us/articles/360004324176-Data-Holder-sector-identifier-uri-Support | Complete | IH
| CRTD.30 | 31/03/21 | Provide guidance with DSB on calculation methodologies for GetMetrics | Complete | IH
| CRTD.32 | 21/04/21 | Define strategy for ecosystem to define JWKS key management best practice | In Progress | IH
	

## Closed Actions this Iteration

| ID | Date raised | Description | Status | Responsible
| ------------- | ------------- |------------- |------------- |------------- |
| CRTD.28 | 10/03/21 | Provide guidance on Brands and white labels usage within the CDR Register. <br /> - Brands article published on this topic: https://cdr-support.zendesk.com/hc/en-us/articles/900005881263-Brands-in-the-Consumer-Data-Right-Ecosystem <br /> - White label article published: https://cdr-support.zendesk.com/hc/en-us/articles/900003938166-White-Labelled-brands-in-the-CDR | Complete | IH
| CRTD.31 | 14/04/21 | Provide guidance with DSB on JWKS best practice strategies | Complete | IH

## Issues for Consultation

### Design Iteration #2

| Issue # | Title | Status | Notes
| ------------- | ------------- |------------- |------------- |
|[169](https://github.com/cdr-register/register/issues/169)| CDR Register OpenID Configuration does not specify token signing algorithm support | Under Analysis | Changes are not anticipated to impact participants|
|[171](https://github.com/cdr-register/register/issues/171)| Deprecation of brand_id in authentication with CDR Register needs to be defined | Under Analysis | Brand_ID scheduled for deprecation. Schedule and transition need to be defined|
|[170](https://github.com/cdr-register/register/issues/170)| Documentation improvement: Clarify `sector_identifier_uri` handling by data holders | Under Approval| Zendesk article will cover this content and will be published once peer review is com-plete |
|[172](https://github.com/cdr-register/register/issues/172)| V1.3.0 DCR introduced fields are not reflected in the swagger definition | Under Analysis | Urgent change in-flight. Will add fields to the response schema. Impact assessment complete. Our current position has been published in the GitHub ticket. Change management requirements will need to be defined and will be published upon approval|
|[84](https://github.com/cdr-register/register/issues/84)| RegistrationProperties states required `software_roles` property missing in definition | Under Analysis | Urgent change in-flight. Will add fields to the response schema. Current position is we will add this as an optional field, defined as a string. Data holders will need to ensure their solution aligns. Change management requirements will need to be defined and will be published upon approval|
|[173](https://github.com/cdr-register/register/issues/173)| SSA Definition does not include the `profile` scope | Under Analysis | Urgent change in-flight. SSA will be updates to include this scope. Expectation is that data holders should be able to handle the profile scope in the SSA once added. CTS can be used to validate this functionality. Current position has been published. Change management requirements will need to be defined and will be published upon approval |
|[79](https://github.com/cdr-register/register/issues/79)| RegistrationProperties `request_object_signing_alg` is optional? | Under Analysis | Urgent change in-flight. Current thinking is that the `request_object_signing_alg` is required to align to the CDS and regardless of whether it is populated in the registration request, it still needs to be used. Analysis complete. All ADRs are providing this field as part of their registration request so it is expected that data holders align. Further analysis is still pending on whether to align this field to the id_token_signed_response_alg and whether it should be mandatory|

## CTS Support
Open forum to discuss CTS related issues

## Other Issues For Discussion
Impact assessment for currently identified issues in the CDR Register Design


## Any other business