## HTTP Request

HTTP Request: <br>
DEMO: ```http://demoapi.uplx.io/api/triage/create```  <br>
LIVE: ```http://liveapi.uplx.io/api/triage/create```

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
  "Triage": {
    "TriageId": "string",
    "Department": "string",
    "PatientId": "string",
    "VisitType": "string",
    "VisitCode": "string",
    "ConsultationId": "string",
    "NurseId": "string",
    "DoctorLicenseNo": "string",
    "TriageDate": 0,
    "Temperature": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "Respiroty": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "HeartRate": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "BloodPressure": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "Oxygen": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "SugarLevel": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "Height": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "Weight": [
      {
        "Unit": "string",
        "Value": 0,
        "Type": "string"
      }
    ],
    "Remarks": "string",
    "Fee": "string",
    "Id": "string"
  },
  "IcPassport": "string",
  "DateOfBirth": 0
}
```

## Attributes - Triage Details
| Attribute | Type | Description |
| --- | --- | --- |
| ```triage``` | Hash of Triage Object | Hash describes the patient triage information. | Yes |
| ```ICPassport``` | String | Patient's Identity  | No |
| ```dateOfBirth``` | Long | Timestamp of patient date of birth **(Unix Epoch time format)** | No |

**Triage Object**
| Attribute | Type | Description |
| --- | --- | --- |
| ```triageId``` | String or Null | Blockchain hashed patient identity | Yes |
| ```department``` | String | Department involve. Example: Anesthesiology & Preoperative Medicine, Dental Services, Emergency Medicine, Family Medicine, etc| No |
| ```visitType``` | String |Patient visit type. Example: Inpatient, Outpatient, Observation | No |
| ```visitCode``` | String | HIS/EMR system generated visitation code | No |
| ```consultationId``` | String | HIS/EMR system generated consultation Id | No |
| ```nurseId``` | String | Blood Code of Patient | No |
| ```doctorLicenseNo``` | String | Doctor lisence number | No |
| ```triageDate``` | String | Timestamp of date this data is created (Unix Epoch time format) | No |
| ```temperature``` | Array of String | Temperature of Patient | No |
| ```respiroty``` | Array of String | Patient respitory rate | No |
| ```heartRate``` | Array of String | Patient heart rate | No |
| ```bloodPressure``` | Array of String |Patient blood pressure | No |
| ```oxygen``` | Array of String | Oxygen level of the patient | No |
| ```SugarLevel``` | Array of String | Sugar level of the patient | No |
| ```height``` | Array of String | Patient height | No |
| ```weight``` | Array of String | Patient weight | No |
| ```Remarks``` |String | Triage comments or remarks | No |
| ```Fee``` | String | Fee amount | No |
| ```Id``` |  String | HIS/EMR system generated Id| No |
