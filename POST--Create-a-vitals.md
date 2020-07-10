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
$vitalData =  array(
                "icPassport"        => $patient_data['pubpid'],
                "dateOfBirth"        => $dob->getTimestamp(),
                "triage"         => array(
                    "triageId"         => $vitalRes['id'],
                    "department"        => $departmentString,
                    "visitType"         => $visitCate['pc_catname'],
                    "visitCode"         => $visit['id'],
                    "consultationId"    => $visit['id'],
                    "nurseId"           => '',
                    "doctorLicenseNo"   => '',
                    "triageDate"        => empty($vitalRes['date']) ? 0 : (new DateTime($vitalRes['date'], new DateTimeZone('UTC')))->getTimestamp(),
                    "temperature"       => $temperatureData,
                    "respiroty"         => $respirotyData,
                    "heartRate"         => $heartRateData,
                    "bloodPressure"     => $bloodPressureData,
                    "oxygen"            => $oxygenData,
                    "sugarLevel"        => '',
                    "height"            => $heightData,
                    "weight"            => $weightData
                )
            );
```

## Attributes - Triage Details
| Attribute | Type | Description |
| --- | --- | --- |
| ```triage``` | Hash of Triage Object | Hash describes the patient triage information. | Yes |
| ```ICPassport``` | String | Patient's Identity  | No |
| ```dateOfBirth``` | Long | Timestamp of patient date of birth **(Unix Epoch time format)** | No |

**TriageObject**
| Attribute | Type | Description |
| --- | --- | --- |
| ```triageId``` | String or Null | Blockchain hashed patient identity | Yes |
| ```department``` | String | Department involve. Example: Anesthesiology & Preoperative Medicine, Dental Services, Emergency Medicine, Family Medicine, etc| No |
| ```visitType``` | String |Patient visit type. Example: Inpatient, Outpatient, Observation | No |
| ```visitCode``` | String | HIS/EMR system generated visitation code
 | No |
| ```consultationId``` | String | HIS/EMR system generated consultation Id | No |
| ```nurseId``` | String | Blood Code of Patient | No |
| ```doctorLicenseNo``` | String | Doctor lisence number | No |
| ```triageDate``` | String | Timestamp of date this data is created (Unix Epoch time format) | No |
| ```temperature``` | String | Temperature of Patient | No |
| ```respiroty``` | String | Patient respitory rate | No |
| ```heartRate``` | String | Patient heart rate | No |
| ```bloodPressure``` | String |Patient blood pressure | No |
| ```oxygen``` | String | Oxygen level of the patient | No |
| ```height``` | String | Patient height | No |
| ```weight``` | String | Patient weight | No |
