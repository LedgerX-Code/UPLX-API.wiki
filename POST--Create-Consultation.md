## HTTP Request

HTTP Request: <br>
DEMO: ```http://demoapi.uplx.io/api/consultation/create``` <br>
LIVE: ```http://liveapi.uplx.io/api/consultation/create```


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
  "consultation": {
    "doctorLicenseNo": "B123443222X3443",
    "orgLicenseNo": "ORG0111123",
    "orgCountry": "Hospital Kelana Jaya",
    "consultedDate": 1585032745,
    "category": "General Consultation",
    "departments": [ "Clinical" ],
    "visitCode": "VX00001",
    "visitType": "Out Patient",
    "remarks": "Patient shows fever symptom",
    "consOutcome": "Require a follow up",
    "fee": 50,
    "id": "11111"
  },
   "ICPassport": "B123443222",
  "dateOfBirth": 1585032745
}
```

## Attributes - Create Consultation
| Attribute | Type | Description |
| --- | --- | --- | 
| ```consultation``` | Hash of Consultation Object | Hash describes the consultation information. | Yes |
| ```ICPassport``` | String | Patient's Identity  | No |
| ```dateOfBirth``` | Long | Timestamp of patient date of birth **(Unix Epoch time format)** | No |

**Consultation Object**
| Attribute | Type | Description | 
| --- | --- | --- | 
| ```doctorLicenseNo``` | String | Doctor Identification | Yes |
| ```orgLicenseNo``` | String | Organization Identification | Yes |
| ```orgCountry``` | String | Hospital/Clinic location (facility) | Yes |
| ```consultedDate``` | Long | Timestamp of patient consultation date **(Unix Epoch time format)** | No |
| ```category``` | String  |Body CheckUp, General Consultation, Follow Up | Yes |
| ```departments``` | Array or String | Department involve. Example: Anesthesiology & Preoperative Medicine, Dental Services, Emergency Medicine, Family Medicine, etc | Yes |
| ```visitCode``` | String | HIS/EMR system generated visitation code | Yes |
| ```visitType``` | String | Patient visit type. Example: Inpatient, Outpatient, Observation | Yes |
| ```remarks``` | String | Consultation comments or remarks | Yes |
| ```consOutcome``` | String | Consultation outcome. Example: Unassign, Resolved, Improved,Status Quo, Worse, Pending Follow up worse change to worsening | Yes |
| ```fee``` | Double | Fee amount | Yes |
| ```id``` | String | HIS/EMR system generated Id | Yes |



