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

## Attributes - Consultation_getbypatient
| Attribute | Type | Description | Co-exist |
| --- | --- | --- | --- |
| ```consultation``` | Hash of Consultation Object | Hash describes the consultation information. | Yes |
| ```type``` | String | The type of the response return. Example: CreatePatient, Consult | No |

**consultation Object**
| Attribute | Type | Description | Co-exist |
| --- | --- | --- | --- |
| ```category``` | String or Null | Body CheckUp, General Consultation, Follow Up | Yes |
| ```consOutcome``` | String | Consultation outcome. Example: Unassign, Resolved, Improved,Status Quo, Worse, Pending Follow up worse change to worsening | No |
| ```consultedDate``` | Long | Timestamp of patient consultation date **(Unix Epoch time format)** | No |
| ```departments``` | String | Anesthesiology & Preoperative Medicine, Dental Services, Emergency Medicine, Family Medicine, etc | No |
| ```doctorLicenseNo``` | String | HIS/EMR system generated Id | No |
| ```fee``` | Double | Timestamp of patient death date **(Unix Epoch time format)** | No |
| ```orgCountry``` | String | Hospital/Clinic location (facility) | No |
| ```orgLicenseNo``` | String | HIS/EMR system generated Id | No |
| ```remarks``` | String | Timestamp of patient death date **(Unix Epoch time format)** | No |
| ```visitCode``` | String | HIS/EMR system generated visitation code| No |
| ```visitType``` | String | Patient visit type. Example: Inpatient, Outpatient, Observation | No |
| ```id``` | String | HIS/EMR system generated Id| No |
| ```facility``` | String | Location of hospital/clinic | No |



