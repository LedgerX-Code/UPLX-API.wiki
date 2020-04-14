## HTTP Request
```
HTTP Request: 
http://demoapi.uplx.io/api/consultation/getbypatient?icPassport=Param1&dob=Param2

PARAMS
Param1: icPassport (Patient's IC or passport)
Param2: dob (Patient's date of birth)

Example: 
http://demoapi.uplx.io/api/consultation/getbypatient?icPassport=B123443222&dob=1585032745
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
        "consultation": {
            "category": "string111",
            "consOutcome": "string11",
            "consultedDate": 0,
            "departments": [],
            "doctorLicenseNo": "string111",
            "fee": 111,
            "orgCountry": "strin111g",
            "orgLicenseNo": "string11",
            "remarks": "string11",
            "visitCode": "string11",
            "visitType": "string11",
            "id": "11111",
            "facility": null
        },
        "type": "Consult"
    },
    {
        "consultation": {
            "category": "string111",
            "consOutcome": "string11",
            "consultedDate": 0,
            "departments": [],
            "doctorLicenseNo": "string111",
            "fee": 111,
            "orgCountry": "strin111g",
            "orgLicenseNo": "string11",
            "remarks": "string11",
            "visitCode": "string11",
            "visitType": "string11",
            "id": "11111",
            "facility": null
        },
        "type": "Consult"
    }
]
```




