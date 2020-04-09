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
            "bloodCode": "string",
            "bodyType": "string",
            "geneticSyndromes": "string",
            "allergies": "string",
            "genderOfOrigin": "string",
            "createdDate": 1585032850654,
            "authorized": [],
            "variables": {
                "gender": "string",
                "healthCard": "string",
                "dietaryRestrictions": "string",
                "smokingFrequency": "string",
                "alcoholConsumption": {
                    "unit": "string",
                    "value": 0
                },
                "weeklyFitnessHours": 0,
                "createdDate": 0,
                "patientId": null
            },
            "location": {
                "postCode": "string",
                "district": "string",
                "state": "string",
                "nationality": "string",
                "birthPlace": "string",
                "accessibilityToHospital": "string",
                "createdDate": 0,
                "patientId": null
            },
            "social": {
                "socialId": "string",
                "maritalStatus": "string",
                "dependency": "string",
                "ethnicity": "string",
                "incomeStatus": "string",
                "income": 0,
                "insuranceType": "string",
                "religon": "string",
                "employmentStatus": "string",
                "criminalBackground": "string",
                "geneticHistory": "string",
                "languageSpoken": "string",
                "createdDate": 0,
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


