## HTTP Request

HTTP Request: <br>
DEMO: ```http://demoapi.uplx.io/api/consultation/getbypatient?icPassport=Param1&dob=Param2``` <br>
LIVE: ```http://liveapi.uplx.io/api/consultation/getbypatient?icPassport=Param1&dob=Param2``` <br>

PARAMS <br>
Param1: icPassport (Patient's IC or passport) <br>
Param2: dob (Patient's date of birth in Unix epoch format)

Example:  <br>
```http://demoapi.uplx.io/api/consultation/getbypatient?icPassport=B123443222&dob=1585032745```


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
            "category": "General Consultation",
            "consOutcome": "Require a follow up",
            "consultedDate": 1585032745,
            "departments": [ "Clinical" ],
            "doctorLicenseNo": "B123443222X3443",
            "fee": 50,
            "orgCountry": "Malaysia",
            "orgLicenseNo": "ORG0111123",
            "remarks": "Patient shows fever symptom",
            "visitCode": "VX00001",
            "visitType": "Out Patient",
            "id": "11111",
            "facility": "UPLX-EaglesHosp"
        },
        "type": "Consult"
    },
    {
        "consultation": {
            "category": "Follow Up",
            "consOutcome": "Patient showing positive recovery",
            "consultedDate": 1585062745,
            "departments": [ "Clinical" ],
            "doctorLicenseNo": "B123443222X3443",
            "fee": 25,
            "orgCountry": "Malaysia",
            "orgLicenseNo": "ORG0111123",
            "remarks": "Patient fever symptom gone",
            "visitCode": "VX00002",
            "visitType": "Out Patient",
            "id": "11112",
            "facility": "UPLX-EaglesHosp"
        },
        "type": "Consult"
    }
]
```

## Attributes - Consultation_getbypatient
| Attribute | Type | Description |
| --- | --- | --- | 
| ```consultation``` | Hash of Consultation Object | Hash describes the consultation information. | Yes |
| ```type``` | String | The type of the response return. Example: CreatePatient, Consult | No |

**Consultation Object**
| Attribute | Type | Description | 
| --- | --- | --- | 
| ```category``` | String | Body CheckUp, General Consultation, Follow Up | Yes |
| ```consOutcome``` | String | Consultation outcome. Example: Unassign, Resolved, Improved,Status Quo, Worse, Pending Follow up worse change to worsening | No |
| ```consultedDate``` | Long | Timestamp of patient consultation date **(Unix Epoch time format)** | No |
| ```departments``` | Array or String | Department involve. Example: Anesthesiology & Preoperative Medicine, Dental Services, Emergency Medicine, Family Medicine, etc | No |
| ```doctorLicenseNo``` | String | Doctor Identification | No |
| ```fee``` | Double | Fee amount | No |
| ```orgCountry``` | String | Hospital/Clinic location (facility) | No |
| ```orgLicenseNo``` | String | Organization Identification | No |
| ```remarks``` | String | Consultation comments or remarks | No |
| ```visitCode``` | String | HIS/EMR system generated visitation code| No |
| ```visitType``` | String | Patient visit type. Example: Inpatient, Outpatient, Observation | No |
| ```id``` | String or Null | HIS/EMR system generated Id| No |
| ```facility``` | String | Location of hospital/clinic | No |



