# Appointments and Scheduling

## Purpose

The Appointments and Scheduling API works with appointments, which are blocks of time that are available for encounters between patients and medical staff. This API is meant to be used exclusively for scheduling, not for getting information about what happened in those blocks of time.

## Endpoint List

* v2.1/appointments/{appointmentId:guid}/dismiss
* v2.1/clinician/appointments/{appointmentId:guid}/flag
* v2/clinicians/appointment-optimization-types
* v2/clinicians/appointment-optimization-types/{code}
* v2.1/clinicians/appointments
* v2.1/clinicians/appointments/{appointmentId:guid}
* v2.1/clinicians/availability-block-rules/{ruleId:guid}/availability-blocks
* v2.1/clinicians/availability-blocks
* v2.1/clinicians/availability-blocks/{availabilityBlockId:guid}
* v2.1/clinicians/availability-blocks/{availabilityBlockId:guid}/rule/{availabilityBlockRuleId:guid}
* v2.1/clinicians/availability-blocks/coverage
* v2.1/patients/appointments
* v2.1/patients/appointments/{appointmentId:guid}
* v2.1/patients/appointments/{appointmentId}
* v2.1/patients/appointments/notify
* v2.1/patients/appointments/self-scheduling/clinicians
* v2.1/patients/appointments/self-scheduling/clinicians/{userId:int}
* v2.1/patients/filtered-appointments
* v2.1/patients/ondemand/availability
* v2.1/patients/scheduled-appointments