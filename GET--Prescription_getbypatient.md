## HTTP Request
```
HTTP Request: 
https://demoapi.uplx.io/api/prescription/getbypatient?icPassport=Param1&dob=Param2

PARAMS
Param1: icPassport (Patient's IC or passport)
Param2: dob (Patient's date of birth)

Example: 
https://demoapi.uplx.io/api/prescription/getbypatient?icPassport=B123443222&dob=1585032745
```

## Headers - Authorization
```
  Key: Authorization
Value: Bearer {your_api_token}

*Change "{your_api_token}" with your api token

Example:
Bearer 9e411c75-e1f0-4b41-9362-e596a36ec587
```

## Response Sample - JSON
```
[
    {
        "consultationId": "11111",
        "patientId": null,
        "procedureId": "string",
        "visitCode": "string",
        "doctorLicenseNo": "string",
        "description": "string",
        "medicines": [
            {
                "drugName": "xxx",
                "drugType": "xxxxxx",
                "dose": "1",
                "route": "sssss",
                "quantity": 100,
                "frequency": "1",
                "validityOfDrug": 1,
                "startedDate": 1585032745,
                "endedDate": 158503274512
            }
        ],
        "id": "1_11111",
        "facility": null
    },
    {
        "consultationId": "11111",
        "patientId": null,
        "procedureId": "string",
        "visitCode": "string",
        "doctorLicenseNo": "string",
        "description": "string",
        "medicines": [
            {
                "drugName": "xxx",
                "drugType": "xxxxxx",
                "dose": "1",
                "route": "sssss",
                "quantity": 100,
                "frequency": "1",
                "validityOfDrug": 1,
                "startedDate": 1585032745,
                "endedDate": 158503274512
            }
        ],
        "id": "2_11111",
        "facility": null
    },
    {
        "consultationId": "11111",
        "patientId": null,
        "procedureId": "string",
        "visitCode": "string",
        "doctorLicenseNo": "string",
        "description": "string",
        "medicines": [
            {
                "drugName": "xxx",
                "drugType": "xxxxxx",
                "dose": "1",
                "route": "sssss",
                "quantity": 100,
                "frequency": "1",
                "validityOfDrug": 1,
                "startedDate": 1585032745,
                "endedDate": 158503274512
            }
        ],
        "id": "2_11111",
        "facility": null
    }
]
```