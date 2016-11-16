# Account Management and SSO

## Purpose

The Account Management and SSO API handles account details and SSO information. Most of these endpoints need some sort of administrative privilege in order to run them, but others can be used without those privileges to double-check initial account setup. In a future version of the API, these will be standardized under the "accounts" resource. The exception to this will be the "hello" resource, which will remain as is (but newly versioned).

## Endpoint List

* v2/account/couser/tokens/{token}/{codesetId}
* v2/account/password
* v2/account/token
* v2/account/user
* v2/account/user/tokens/{token}/{codesetId}
* v2/admin/patients/send-onboarding-email
* v2/admin/pendingaccounts
* v2/admin/pendingaccounts/{id}
* v2/clinicians/staffaccounts
* v2/clinicians/staffs/activation
* v2.1/hello/api-keys
* v2/patient/onboard/createPassword
* v2/patients/account-activation
* v2/patients/accountsettings