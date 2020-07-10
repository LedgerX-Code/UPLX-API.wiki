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
| ```visitType``` | String | Blood Code of Patient | No |
| ```visitCode``` | String | Blood Code of Patient | No |
| ```consultationId``` | String | Blood Code of Patient | No |
| ```nurseId``` | String | Blood Code of Patient | No |
| ```doctorLicenseNo``` | String | Blood Code of Patient | No |
| ```triageDate``` | String | Blood Code of Patient | No |
| ```temperature``` | String | Blood Code of Patient | No |
| ```respiroty``` | String | Blood Code of Patient | No |
| ```heartRate``` | String | Blood Code of Patient | No |
| ```bloodPressure``` | String | Blood Code of Patient | No |
| ```oxygen``` | String | Blood Code of Patient | No |
| ```height``` | String | Blood Code of Patient | No |
| ```weight``` | String | Blood Code of Patient | No |
