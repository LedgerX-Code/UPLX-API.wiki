## HTTP Request
```
HTTP Request: 
http://demoapi.uplx.io/api/patient/create

```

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
  "patient": {
    "$class": "org.acme.pii.Patient",
    "bloodCode": "string",
    "bodyType": "string",
    "geneticSyndromes": "string",
    "allergies": "string",
    "genderOfOrigin": "string",
    "createdDate": 0,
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
      "createdDate": 0
    },
    "location": {
      "$class": "org.acme.pii.PatientLocation",
      "postCode": "string",
      "district": "string",
      "state": "string",
      "nationality": "string",
      "birthPlace": "string",
      "accessibilityToHospital": "string",
      "createdDate": 0
    },
    "social": {
      "$class": "org.acme.pii.PatientSocial",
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
      "createdDate": 0
    }
  },
  "ICPassport": "B12344",
  "dateOfBirth": 1585032745
}
```


