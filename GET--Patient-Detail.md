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
**Patient Detail Object**
| Attribute | Type | Description | Co-exist |
| --- | --- | --- | --- |
| patient | Hash of Patient Object | Hash describes the patient information. | Yes |
| patientId | String or Null | Patient detail identity | Yes |
| bloodCode | String | Blood Code of Patient | No |
| bodyType | String | Blood type of the patient. Example: Mesomorph/endomorph/ectomorph | No |
| allergies | String | Allergic reaction to food/medicines | No |
| genderOfOrigin | String | Gender at time of patient registration | Yes |
| createdDate | Long | Timestamp of created date | Yes |
| authorized | Array | Array of authorized information | No |
| variables | Hash of Variables Object | Hash describes the patient's variables information. | Yes |
| location | Hash of Location Object| Hash describes the patient's location information. | Yes |
| social | Hash of Social Object| Hash describes the patient's social information. | Yes |
| dateOfDeath | Long | Timestamp of patient death date | No |
| reasonOfDeath | String | Cause of death | No  |
| type | String | The type of the response return. Example: CreatePatient | No |




