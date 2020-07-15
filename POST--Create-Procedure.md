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




