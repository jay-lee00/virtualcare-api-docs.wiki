# Hospitals and Staff

## Purpose

The Hospitals and Staff API handles information about hospitals and the staff that work there, including doctors, nurses, and other clinicians. In the future, these endpoints will be standardized under the "hospitals" resource.

## Endpoint List

* v2/admin/clients
* v2/admin/clients/{hospitalId:int}
* v2/admin/clients/{hospitalId:int}/contacts
* v2/admin/clients/{hospitalId:int}/contacts/{contactId:int}
* v2/admin/clients/{hospitalId:int}/seats
* v2/admin/clients/{hospitalId:int}/sites
* v2/admin/clients/{hospitalId:int}/sites/{siteId:int}
* v2/admin/clients/types
* v2/admin/hospitals/{hospitalId}/locations
* v2/admin/hospitals/settings/{hospitalId}
* v2/admin/userstaffprofile
* v2/clinicianprofiles
* v2/clinicianprofiles/{id}
* v2/clinicians/{userId}/hospitals/{hospitalId}/roles
* v2/clinicians/{userId}/limit
* v2/clinicians/{userId}/tags
* v2/clinicians/groups
* v2/clinicians/groups/{groupId}
* v2/clinicians/groups/{groupId}/clinicians/{clinicianId}
* v2/clinicians/hospitals/{hospitalId}/tags
* v2/clinicians/patientinteraction
* v2/clinicians/patients
* v2/clinicians/pendingstaffprofile
* v2/clinicians/pendingstaffprofile/{pendingUserId}
* v2.1/clinicians/profile
* v2.1/clinicians/profile-images
* v2/clinicians/staffprofile
* v2/clinicians/staffprofiles/{profileId}
* v2/clinicians/staffprofiles/{userId}
* v2/clinicians/staffprofiles/{userId}/reactivate
* v2/clinicians/staffs/{adminUserId}/tags
* v2/clinicians/tags
* v2/clinicians/tags/{id}
* v2/clinicians/tags/{id}/staff
* v2/departments/hospital/{hospitalId}
* v2/doctorspeciality/hospital/{hospitalId}
* v2/hospital
* v2/hospital/{hospitalId:int}
* v2/hospitalAddress
* v2/hospitaladdress/{id}
* v2/hospitals
* v2/hospitals/providers/{partialName}
* v2/hospitals/stafflist
* v2/locations
* v2/locations/{id}
* v2.1/patients/profile-images
* v2/physicians
* v2/physicians/{id:int}
* v2.1/physicians/{physicianId}/online-status
* v2/physicians/consultation/medicalcodes
* v2/physicians/consultations/activeconsultations
* v2/physicians/consultations/activeconsultations/{consultationId}
* v2/physicians/medicalcodes
* v2/physicians/medicalcodingsconfiguration/{consultationId}
* v2/physicians/soapnotes
* v2.1/providers
* v2.1/providers/{hospitalId:int}
* v2.1/providers/{hospitalId:int}/clinicians
* v2.1/providers/{hospitalId:int}/patients
* v2.1/providers/{hospitalId:int}/patients/{patientId:int}
* v2.1/providers/{hospitalId:int}/users/{clinicianUserId:int}/clinician/person
* v2.1/providers/list/{partialName}
* v2.1/providers/profile-images