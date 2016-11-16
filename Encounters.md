# Encounters

## Purpose

The Encounters API handles interactions between patients and medical staff. Medical staff can be doctors, nurses, or a number of other hospital positions. The v2 API refers to encounters in multiple terms, and their functionality can be found under a variety of resources. These endpoints will be standardized under the "encounters" resource in a future version of the API. All endpoints listed here are part of the Encounters API. Some duplications exist among the v2 and v2.1 endpoints, where the same functionality exists under renamed endpoints.

## Endpoint List

* v2/admin/consultations
* v2/clinicians/consultations/{consultation:int}
* v2.1/clinicians/consultations/{id:int}
* v2.1/clinicians/consultations/{id:int}/verbose
* v2.1/clinicians/consultations/{id}/markasfullfill
* v2.1/clinicians/consultations/{id}/participant-video-key
* v2/clinicians/dashboard/consultations/{startDate}/{endDate}
* v2/consultations/{consultationId}/snapshots
* v2/consultations/{consultationId}/snapshots/{shapshotFileId}
* v2/consultations/events
* v2/participants/appointments
* v2.1/participants/consultations
* v2/patients/{patientId:int}/consultations
* v2/patients/{patientId}/consultations/status/{statusId}
* v2.1/patients/{personId:guid}/encounters
* v2/patients/activeconsultations/{consultationId}
* v2/patients/activeconsultations/{consultationId}/alive-timestamp
* v2/patients/availableconsultations
* v2/patients/consultations
* v2/patients/consultations/{consultationId:int}/all
* v2/patients/consultations/{consultationId:int}/intake
* v2/patients/consultations/{consultationId}/connection-status
* v2.1/patients/consultations/{consultationid}/markasfullfill
* v2/patients/consultations/{consultationId}/participants
* v2/patients/consultations/{consultationId}/participants/tokens
* v2/patients/consultations/activeconsultations
* v2.1/patients/consultations/on-demand
* v2/patients/consultations/participants
* v2/patients/consultations/participants/{participantId}
* v2/patients/consultations/participants/{participantId}/invitation
* v2/patients/consultations/participants/{participantId}/tokens
* v2/physicians/appointments/{id}
* v2/physicians/appointments/{id}/all
* v2/physicians/appointments/{id}/videokey
* v2/schedule/concern/primary
* v2/schedule/concern/primary/other
* v2/schedule/concern/secondary
* v2/schedule/concern/secondary/other
* v2/schedule/consultations/{id:int}