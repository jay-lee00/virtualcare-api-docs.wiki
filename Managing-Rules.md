The VCM system uses the rules to determine allowing or disallowing certain category of user activities, such as patient registration or patient visibility. You manage your rules by adding, editing, and removing rules.

*Note:* This page is still being built out. If you don't see what you feel you need, please contact us for support.

## Rule Categories
Currently only `RegistrationAvailability` rule category is supported.

* RegistrationAvailability: "Allow Patients to Register if"

## <a name="listRules"></a>Listing Rules
To see your rules, you can request a list of rules stored in the system.

To use this endpoint, make a get request to `v2.1/admin/rules?providerId=***`. The "ProviderId" query string parameter is required and must be set to your provider ID. This is the same ID used as the "hospital" ID in other calls.

There are many query string parameters you can use to narrow the list, but if you do not include any, you will get a full list. The optional query string parameters you can use include:

* ruleTemplateId - (GUID) A string indicate what type of rules of the search.  Currently only one rule type "40C8B5DD-F032-4E11-82DA-744DB8D47A00" (Subject Address Rule) is supported.
* statusCode - (integer) The status of returned rules.  1 for active, 2 for deleted.
* maxRows - (integer) The maximum number of rows should be returned.

If there are rules in the system matching the criteria, you will get back an object with an array of [rules](https://sandbox.connectedcare.md/api/Help/ResourceModel?modelName=IRuleResponse) in the data field.

Note that you must provide a bearer authentication token for a user that has permission to view availability blocks for the provider.

### Example:

The following example shows us requesting the availability blocks for one specific day.

#### Request
**GET** https://sandbox.connectedcare.md/api/v2.1/admin/rules?providerId=126&statusCode=1

Headers Sent:
* X-Developer-Id: ****
* X-Api-Key: ****
* Authorization: Bearer ****

#### Response
Response Code (Success): 200 OK
```json
{
    "data": [
        {
            "ruleTemplate": {
                "ruleSet": {
                    "createdDate": "2016-06-04T01:03:17.943Z",
                    "createdByUserId": 447,
                    "ruleCategoryId": 1,
                    "id": "2a727528-2247-4ded-8ac2-b9778a3c1219",
                    "description": "Patient Registration Rules",
                    "satisfiedMessage": "Allowed to register",
                    "unsatisfiedMessage": "Not allowed to register",
                    "statusCode": 1
                },
                "createdDate": "2016-06-04T01:18:58.477Z",
                "createdByUserId": 447,
                "ruleSetId": "2a727528-2247-4ded-8ac2-b9778a3c1219",
                "ruleTypeId": 1,
                "priority": 1,
                "imagePath": "/images/subject_address_rule.png",
                "id": "40c8b5dd-f032-4e11-82da-744db8d47a00",
                "description": "Subject Address Rules",
                "satisfiedMessage": "satified",
                "unsatisfiedMessage": "unsatified",
                "statusCode": 1
            },
            "version": 1,
            "createdDate": "2016-06-04T07:50:32.413Z",
            "createdByUserId": 447,
            "subjectAddresses": [
                {
                    "countryCode": "us",
                    "stateCode": "ny",
                    "city": "New York City"
                },
                {
                    "countryCode": "us",
                    "stateCode": "ny",
                    "city": "Buffalo"
                }
            ],
            "ruleTemplateId": "40c8b5dd-f032-4e11-82da-744db8d47a00",
            "providerId": 126,
            "conditionTypeId": 1,
            "conditionSource": 1,
            "sequence": 1,
            "id": "31480ca6-c7f9-4330-8c5c-68097a368805",
            "description": "Somewhere in NY state.",
            "satisfiedMessage": "Welcome to NY",
            "unsatisfiedMessage": "Bye Bye!",
            "statusCode": 1
        },
        {
            "ruleTemplate": {
                "ruleSet": {
                    "createdDate": "2016-06-04T01:03:17.943Z",
                    "createdByUserId": 447,
                    "ruleCategoryId": 1,
                    "id": "2a727528-2247-4ded-8ac2-b9778a3c1219",
                    "description": "Patient Registration Rules",
                    "satisfiedMessage": "Allowed to register",
                    "unsatisfiedMessage": "Not allowed to register",
                    "statusCode": 1
                },
                "createdDate": "2016-06-04T01:18:58.477Z",
                "createdByUserId": 447,
                "ruleSetId": "2a727528-2247-4ded-8ac2-b9778a3c1219",
                "ruleTypeId": 1,
                "priority": 1,
                "imagePath": "/images/subject_address_rule.png",
                "id": "40c8b5dd-f032-4e11-82da-744db8d47a00",
                "description": "Subject Address Rules",
                "satisfiedMessage": "satified",
                "unsatisfiedMessage": "unsatified",
                "statusCode": 1
            },
            "version": 1,
            "createdDate": "2016-06-04T06:03:13.69Z",
            "createdByUserId": 447,
            "subjectAddresses": [
                {
                    "countryCode": "us",
                    "stateCode": "ca",
                    "city": "los angeles",
                    "postalCode": "90001"
                },
                {
                    "countryCode": "us",
                    "stateCode": "ca",
                    "city": "los angeles",
                    "postalCode": "90002"
                },
                {
                    "countryCode": "us",
                    "stateCode": "ca",
                    "city": "beverly hills"
                },
                {
                    "countryCode": "us",
                    "stateCode": "ca",
                    "postalCode": "90210"
                },
                {
                    "countryCode": "us",
                    "stateCode": "ca",
                    "city": "santa monica",
                    "postalCode": "90401"
                },
                {
                    "countryCode": "us",
                    "stateCode": "ca",
                    "city": "santa monica",
                    "postalCode": "90402"
                }
            ],
            "ruleTemplateId": "40c8b5dd-f032-4e11-82da-744db8d47a00",
            "providerId": 126,
            "conditionTypeId": 1,
            "conditionSource": 1,
            "sequence": 1,
            "id": "f17db548-a552-47b1-b19a-1fc52911a472",
            "description": "Somewhere in greater LA area.",
            "satisfiedMessage": "Welcome to LA",
            "unsatisfiedMessage": "Bye Bye!",
            "statusCode": 1
        }
    ],
    "message": "2/2",
    "total": 2
}
```
