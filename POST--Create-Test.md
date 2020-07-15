## HTTP Request

HTTP Request: <br>
DEMO: ```http://demoapi.uplx.io/api/test/create``` <br>
LIVE: ```http://liveapi.uplx.io/api/test/create```

## Headers - Authorization
```
  Key: Authorization
Value: Bearer {your_api_token}

*Change "{your_api_token}" with your api token

Example:
Bearer 9e411c75-e1f0-4b41-9362-e596a36ec587
```

## Body - JSON
```
{
  "Test": {
    "TestKit": "string",
    "TestType": "string",
    "Remarks": "string",
    "Employer": "string",
    "LabId": "string",
    "LabStaff": "string",
    "Location": "string",
    "TestedDate": 0,
    "ReturnedDate": 0,
    "TestResult": "string",
    "Comment": "string",
    "Photo": "string",
    "File": "string",
    "Fee": 0,
    "Facility": "string"
  },
  "IcPassport": "string",
  "DateOfBirth": 0
}
```

## Attributes - Create Consultation
| Attribute | Type | Description |
| --- | --- | --- | 
| ```test``` | Hash of TestObject | Hash describes the test information. | Yes |
| ```ICPassport``` | String | Patient's Identity  | No |
| ```dateOfBirth``` | Long | Timestamp of patient date of birth **(Unix Epoch time format)** | No |

**Consultation Object**
| Attribute | Type | Description | 
| --- | --- | --- | 
| ```TestKit``` | String | Doctor Identification | Yes |
| ```TestType``` | String | Organization Identification | Yes |
| ```Employer``` | String | Hospital/Clinic location (facility) | Yes |
| ```LabId``` | String | Hospital/Clinic location (facility) | Yes |
| ```LabStaff``` | String | Hospital/Clinic location (facility) | Yes |
| ```Location``` | String | Hospital/Clinic location (facility) | Yes |
| ```TestedDate``` | String | Hospital/Clinic location (facility) | Yes |
| ```ReturnedDate``` | String | Hospital/Clinic location (facility) | Yes |
| ```TestResult``` | String | Hospital/Clinic location (facility) | Yes |
| ```Comment``` | String | Hospital/Clinic location (facility) | Yes |
| ```Photo``` | String | Hospital/Clinic location (facility) | Yes |
| ```File``` | String | Hospital/Clinic location (facility) | Yes |
| ```Fee``` | String | Hospital/Clinic location (facility) | Yes |
| ```Facility``` | String | Hospital/Clinic location (facility) | Yes |

