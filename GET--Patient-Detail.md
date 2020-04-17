## HTTP Request
```
HTTP Request: 
http://demoapi.uplx.io/api/patient/details?icPassport=Param1&dob=Param2

PARAMS
Param1: icPassport (Patient's IC or passport)
Param2: dob (Patient's date of birth)

Example: 
http://demoapi.uplx.io/api/patient/details?icPassport=B123443222&dob=1585032745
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
       "patient": {
            "patientId": null,
            "bloodCode": "",
            "bodyType": "",
            "geneticSyndromes": "",
            "allergies": "",
            "genderOfOrigin": "Male",
            "createdDate": 1586245803,
            "authorized": [],
            "variables": {
                "gender": "Male",
                "healthCard": "",
                "dietaryRestrictions": "",
                "smokingFrequency": "",
                "alcoholConsumption": {
                    "unit": "",
                    "value": 0
                },
                "weeklyFitnessHours": 0,
                "createdDate": 1586245803,
                "patientId": null
            },
            "location": {
                "postCode": "52200",
                "district": "Kuala Lumpur",
                "state": "Kuala Lumpur",
                "nationality": "Malaysia",
                "birthPlace": "",
                "accessibilityToHospital": "",
                "createdDate": 1586245803,
                "patientId": null
            },
            "social": {
                "socialId": "",
                "maritalStatus": "married",
                "dependency": "3",
                "ethnicity": "",
                "incomeStatus": "",
                "income": 6000,
                "insuranceType": "",
                "religon": "",
                "employmentStatus": "Businessman",
                "criminalBackground": "",
                "geneticHistory": "",
                "languageSpoken": "chinese",
                "createdDate": 1586245803,
                "patientId": null,
                "educationLevel": null
            },
            "dateOfDeath": 0,
            "reasonOfDeath": null
        },
        "type": "CreatePatient"
    }
]
```

## Attributes
**Patient Object**
| Attribute | Type | Description |
| --- | --- | --- |
| patientId | String | dsds |
| bloodCode | String | dsa |
| bodyType | String | dsa |
| allergies | String | dsa |
| genderOfOrigin | String | dsa |
| createdDate | String | dsa |
| authorized | String | dsa |
| variables | String | dsa |
| gender | String | dsa |
| healthCard | String | dsa |
| dietaryRestrictions | String | dsa |
| smokingFrequency | String | dsa |
| alcoholConsumption | String | dsa |
| unit | String | dsa |
| value | String | dsa |
| value | String | dsa |
| value | String | dsa |



