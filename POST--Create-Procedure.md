## HTTP Request

HTTP Request: <br>
DEMO: ```http://demoapi.uplx.io/api/procedure/create```  <br>
LIVE: ```http://liveapi.uplx.io/api/procedure/create```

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
  "Procedure": {
    "ProcedureId": "string",
    "PrescriptionId": "string",
    "PatientId": "string",
    "ConsultationId": "string",
    "DoctorLicenseNo": "string",
    "ProcedureOrder": "string",
    "ProcedureName": "string",
    "Facility": 0,
    "ProcedureCode": 0,
    "VisitType": "string",
    "VisitCode": "string",
    "StartedDate": 0,
    "EndedDate": 0,
    "TreatmentDate": 0,
    "PatientStage": "string",
    "ProcedureState": "string"
  },
  "IcPassport": "string",
  "DateOfBirth": 0
}
```

## Attributes - Procedure Details
| Attribute | Type | Description |
| --- | --- | --- |
| ```procudeure``` | Hash of ProcedureObject | Hash describes the patient procedure information. | Yes |
| ```ICPassport``` | String | Patient's Identity  | No |
| ```dateOfBirth``` | Long | Timestamp of patient date of birth **(Unix Epoch time format)** | No |

**Procedure Object**
| Attribute | Type | Description |
| --- | --- | --- |
| ```ProcedureId``` | String | Procedure Id| Yes |
| ```PrescriptionId``` | String | HIS/EMR system generated prescription Id | Yes |
| ```PatientId``` | String | Blockchain hashed patient identity | Yes |
| ```ConsultationId``` | String | Blockchain hashed consultation identity | Yes |
| ```ProcedureOrder``` | String | HIS/EMR system generated Id | Yes |
| ```ProcedureName``` | String | The name of the procedure: HIV Program| Yes |
| ```Facility``` | String | Location of hospital/clinic | Yes |
| ```VisitType``` | String | Inpatient, Outpatient, Observation | Yes |
| ```VisitCode``` | String | HIS/EMR system generated visitation code| Yes |
| ```StartedDate``` | String | Date and time of procedure start | Yes |
| ```EndedDate``` | String | Date and time of procedure end | Yes |
| ```TreatmentDate``` | String | Date and time of the treatment | Yes |
| ```PatientStage``` | String | Initial stage, Stage 1, Stage 2| Yes |
| ```ProcedureState``` | String | Clinical stage 1, Clinical Stage 3| Yes |






