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