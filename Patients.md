# Patients

## Purpose

The Patients API accesses and modifies data about patients. The current v2 API has this functionality spread over various endpoints corresponding loosely to who may access this data. In a future version of the API, the endpoints will be standardized according to their function under the "patients" resource.

## Endpoint List

* v2/admin/patient/{patientId}/dependent
* v2/admin/patient/{patientId}/dependent/{dependentId}/relationship
* v2/admin/patients
* v2/admin/patients/{id:int}
* v2/admin/patients/onboardEmailSetting
* v2/clinicians/dashboard/{chartName}/{startDate}/{endDate}/{measureType}
* v2/clinicians/dashboard/patientslocations/{startDate}/{endDate}
* v2/familygroups/couser
* v2/familygroups/dependents
* v2/patients
* v2/patients/{email}/mail
* v2/patients/{patientId:int}/familygroup/adults
* v2/patients/{patientId:int}/familyprofiles/dependents
* v2.1/patients/{patientId}/details
* v2.1/patients/authorized-patients
* v2/patients/couser-tokens/{token}/email
* v2/patients/couser-tokens/{token}/patient-profile
* v2/patients/cousers
* v2.1/patients/cousers/{patientId}
* v2.1/patients/details
* v2/patients/familygroup/{patientId}/relationship
* v2/patients/familygroup/adults
* v2/patients/familyprofiles/dependents
* v2.1/patients/favorite-clinicians
* v2.1/patients/favorite-clinicians/{targetId}
* v2/patients/medicalhistory/{patientId:int}
* v2/patients/payments
* v2/patients/profile
* v2/patients/profile/{patientId}
* v2/patients/profiles/{patientId}
* v2/patients/scheduledconsultations
* v2/patients/single-trip-registration
* v2/patients/single-trip-registration/resend-onboarding-email
* v2/patients/updateuserprofile
* v2/patients/userprofile