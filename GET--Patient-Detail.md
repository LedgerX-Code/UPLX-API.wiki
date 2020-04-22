## HTTP Request

HTTP Request: <br>
DEMO: ```http://demoapi.uplx.io/api/patient/details?icPassport=Param1&dob=Param2``` <br>
DEMO: ```http://liveapi.uplx.io/api/patient/details?icPassport=Param1&dob=Param2``` 

PARAMS <br>
Param1: icPassport (Patient's IC or passport) <br>
Param2: dob (Patient's date of birth)

Example: <br>
```http://demoapi.uplx.io/api/patient/details?icPassport=B123443222&dob=1585032745```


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

## Attributes - Patient Details
| Attribute | Type | Description |
| --- | --- | --- |
| ```patient``` | Hash of Patient Object | Hash describes the patient information. | Yes |
| ```type``` | String | The type of the response return. Example: CreatePatient | No |

**Patient Object**
| Attribute | Type | Description |
| --- | --- | --- |
| ```patientId``` | String or Null | Blockchain hashed patient identity | Yes |
| ```bloodCode``` | String | Blood Code of Patient | No |
| ```bodyType``` | String | Blood type of the patient. Example: Mesomorph/endomorph/ectomorph | No |
| ```allergies``` | String | Allergic reaction to food/medicines | No |
| ```genderOfOrigin``` | String | Gender at time of patient registration | Yes |
| ```createdDate``` | Long | Timestamp of created date **(Unix Epoch time format)** | Yes |
| ```authorized``` | Array | Array of authorized information | No |
| ```variables``` | Hash of Variables Object | Hash describes the patient's variables information. | Yes |
| ```location``` | Hash of Location Object| Hash describes the patient's location information. | Yes |
| ```social``` | Hash of Social Object| Hash describes the patient's social information. | Yes |
| ```dateOfDeath``` | Long | Timestamp of patient death date **(Unix Epoch time format)** | No |
| ```reasonOfDeath``` | String | Cause of death | No  |


**Variables Object**
| Attribute | Type | Description |
| --- | --- | --- | 
| ```gender``` | String | Override if gender has changed | Yes |
| ```healthCard``` | String | Health card id/number | No |
| ```dietaryRestrictions``` | String | Food that patient avoids | No |
| ```smokingFrequency``` | String | Cigarette sticks per week | No |
| ```alcoholConsumption``` | Hash of Alcohol Consumption Object | Hash describes the alcohol consumption information. | No |
| ```unit``` | String | An attribute of Alcohol Consumption Object. Unit of alcohol consumed per week. Example: ml | No |
| ```value``` | String | An attribute of Alcohol Consumption Object. Amount of alcohol consumed per week| No |
| ```weeklyFitnessHours``` | Double | Blood Code of Patient | No |
| ```createdDate``` | Long | Timestamp of patient death date **(Unix Epoch time format)** | Yes |
| ```patientId``` | String or Null | Blockchain hashed patient identity  | Yes |


**Location Object**
| Attribute | Type | Description |
| --- | --- | --- |
| ```postCode``` | String | Postal Code of patient at point of registration | Yes |
| ```district``` | String | District of patient at point of registration | No |
| ```nationality``` | String | Nationality at point of registration | No |
| ```birthPlace``` | String | Birth Placeat point of registration| No |
| ```accessibilityToHospital``` | String | Travel vehicle used for patient to access the hospital | No |
| ```createdDate``` | Long | Timestamp of patient death date **(Unix Epoch time format)** | Yes |
| ```patientId``` | String or Null | Blockchain hashed patient identity  | Yes |


**Social Object**
| Attribute | Type | Description | 
| --- | --- | --- |
| ```socialId``` | String | Social identifier | Yes |
| ```maritalStatus``` | String | Marital status of patient | No |
| ```dependency``` | String | Parents/children/kin of patient | No |
| ```ethnicity``` | String | Ethnicity of patient | No |
| ```incomeStatus``` | String | Income status of patient | No |
| ```income``` | Double | Income amount | No |
| ```insuranceType``` | String | Insurance Type/ Insurance Company | No |
| ```religon``` | String | Religious views  | No |
| ```employmentStatus``` | String | Current employment status  | No |
| ```criminalBackground``` | String | Criminal record (if any) | No |
| ```geneticHistory``` | String | Family genetic history (heart disease/cancer/diabetes)  | No |
| ```languageSpoken``` | String | Language(s) spoken  | No |
| ```createdDate``` | Long | Timestamp of patient death date **(Unix Epoch time format)** | Yes |
| ```patientId``` | String or Null | Blockchain hashed patient identity  | Yes |
| ```educationLevel``` | String | Uneducated, PMR, SPM, Diploma | No |
