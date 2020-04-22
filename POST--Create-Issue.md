## HTTP Request

HTTP Request: <br>
DEMO: ```http://demoapi.uplx.io/api/issue/create``` <br>
LIVE: ```http://liveapi.uplx.io/api/issue/create```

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
  "issue": {
      "issueId": "21",
      "issueType": "Surgery",
      "title": "appendectomy",
      "visitType": "Out Patient",
      "visitCode": "VC00012",
      "consultationId": "C0000123",
      "issueDate": 1586667000,
      "beginDate": 1586386800,
      "endDate": 1586473200,
      "occurrence": "First",
      "referredBy": "",
      "remarks": "",
      "outCome": ""
  },
   "ICPassport": "B123443222",
  "dateOfBirth": 1585032745
}
```

## Attributes - List Of Issue
| Attribute | Type | Description |
| --- | --- | --- |
| ```issue``` | Hash of Issue Object | Hash describes the issue information. | Yes |
| ```ICPassport``` | String | Patient's Identity  | No |
| ```dateOfBirth``` | Long | Timestamp of patient date of birth **(Unix Epoch time format)** | No |

**Issue Object**
| Attribute | Type | Description |
| --- | --- | --- |
| ```issueId``` | String | HIS/EMR system generated Id | Yes |
| ```issueType``` | String | Issue Type | Yes |
| ```title``` | String | Issue Title | Yes |
| ```visitCode``` | String | HIS/EMR system generated visitation code| No |
| ```visitType``` | String | Type of visit. Example: Inpatient, Outpatient, Observation | No  |
| ```consultationId``` | String | HIS/EMR system generated consultation Id | No |
| ```issueDate``` | Long | Timestamp of date this data is created **(Unix Epoch time format)** | Yes |
| ```beginDate``` | Long | Timestamp of Issue Begin Date **(Unix Epoch time format)** | Yes |
| ```endDate``` | Long | Timestamp of Issue End Date **(Unix Epoch time format)** | Yes |
| ```occurrence``` | String | Issue Occurrence | No |
| ```referredBy``` | String | Issue Referred By | Yes |
| ```remarks``` | String | Issue remarks | Yes |
| ```outCome``` | String | Unassign, Resolved, Improved, Status Quo, Worse, Pending Followup worse change to worsening | No |

