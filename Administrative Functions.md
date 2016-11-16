# Administrative Functions

## Purpose

Administrative functions are not an API themselves; they are part of various other APIs as places where certain data are only available to those with the proper privileges. All administrative functions are consolidated in this section, but they are also present in the APIs they are normally encapuslated in. When the APIs are standardized in the future, these endpoints will likely be structured differently, but it will remain obvious that they require administrative privileges.

## Endpoint List

* v2/admin/clients
* v2/admin/clients/{hospitalId:int}
* v2/admin/clients/{hospitalId:int}/contacts
* v2/admin/clients/{hospitalId:int}/contacts/{contactId:int}
* v2/admin/clients/{hospitalId:int}/seats
* v2/admin/clients/{hospitalId:int}/sites
* v2/admin/clients/{hospitalId:int}/sites/{siteId:int}
* v2/admin/clients/types
* v2/admin/consultations
* v2/admin/hospitals/{hospitalId}/locations
* v2/admin/hospitals/settings/{hospitalId}
* v2/admin/integration-logs
* v2/admin/log-messages
* v2/admin/patient/{patientId}/dependent
* v2/admin/patient/{patientId}/dependent/{dependentId}/relationship
* v2/admin/patients
* v2/admin/patients/{id:int}
* v2/admin/patients/onboardEmailSetting
* v2/admin/patients/send-onboarding-email
* v2/admin/pendingaccounts
* v2/admin/pendingaccounts/{id}
* v2.1/admin/postalcodes
* v2.1/admin/postalcodes/{id}
* v2.1/admin/rules
* v2.1/admin/rules/{id}
* v2.1/admin/rules/{id}/patient-organization-rules
* v2.1/admin/rules/{id}/subject-address-rules
* v2.1/admin/rules/{id}/subject-distance-rules
* v2.1/admin/rules/patient-organization-rules
* v2.1/admin/rules/rule-categories
* v2.1/admin/rules/rule-sets
* v2.1/admin/rules/rule-sets/{id}
* v2.1/admin/rules/rule-templates
* v2.1/admin/rules/rule-templates/{id}
* v2.1/admin/rules/subject-address-meta-rules
* v2.1/admin/rules/subject-address-rules
* v2.1/admin/rules/subject-distance-rules
* v2/admin/snapservices/logs/{id}
* v2/admin/userstaffprofile