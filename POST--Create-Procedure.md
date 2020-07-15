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
| ```ProcedureId``` | String | Blockchain hashed patient identity | Yes |
| ```PrescriptionId``` | String | Blockchain hashed patient identity | Yes |
| ```PatientId``` | String | Blockchain hashed patient identity | Yes |
| ```ConsultationId``` | String | Blockchain hashed patient identity | Yes |
| ```ProcedureOrder``` | String | Blockchain hashed patient identity | Yes |
| ```ProcedureName``` | String | Blockchain hashed patient identity | Yes |
| ```Facility``` | String | Blockchain hashed patient identity | Yes |
| ```VisitType``` | String | Blockchain hashed patient identity | Yes |
| ```VisitCode``` | String | Blockchain hashed patient identity | Yes |
| ```StartedDate``` | String | Blockchain hashed patient identity | Yes |
| ```EndedDate``` | String | Blockchain hashed patient identity | Yes |
| ```TreatmentDate``` | String | Blockchain hashed patient identity | Yes |
| ```PatientStage``` | String | Blockchain hashed patient identity | Yes |
| ```ProcedureState``` | String | Blockchain hashed patient identity | Yes |






