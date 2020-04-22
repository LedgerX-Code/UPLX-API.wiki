## HTTP Request

HTTP Request: <br>
DEMO: ```https://demoapi.uplx.io/api/prescription/getbypatient?icPassport=Param1&dob=Param2``` <br>
DEMO: ```https://liveapi.uplx.io/api/prescription/getbypatient?icPassport=Param1&dob=Param2``` <br>

PARAMS <br>
Param1: icPassport (Patient's IC or passport) <br>
Param2: dob (Patient's date of birth)

Example: <br>
```https://demoapi.uplx.io/api/prescription/getbypatient?icPassport=B123443222&dob=1585032745```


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
        "consultationId": "11111",
        "patientId": null,
        "procedureId": "",
        "visitCode": "VC0000123",
        "doctorLicenseNo": "DC00003245",
        "description": "",
        "medicines": [
            {
                "drugName": "Aspirin C",
                "drugType": "Solid",
                "dose": "1",
                "route": "Oral",
                "quantity": 100,
                "frequency": "1",
                "validityOfDrug": 1,
                "startedDate": 1585032745,
                "endedDate": 158503274512
            }
        ],
        "id": "1_11111",
        "facility": "UPLX-EaglesHosp"
    },
    {
        "consultationId": "11112",
        "patientId": null,
        "procedureId": "",
        "visitCode": "VC0000124",
        "doctorLicenseNo": "DC00003245",
        "description": "For asthma",
        "medicines": [
            {
                "drugName": "Aspirin C",
                "drugType": "Liquid",
                "dose": "1",
                "route": "Oral",
                "quantity": 100,
                "frequency": "1",
                "validityOfDrug": 1,
                "startedDate": 1585032745,
                "endedDate": 158503274512
            }
        ],
        "id": "2_11111",
        "facility": "UPLX-EaglesHosp"
    },
    {
        "consultationId": "11113",
        "patientId": null,
        "procedureId": "",
        "visitCode": "VC0000125",
        "doctorLicenseNo": "DC00003245",
        "description": "For asthma",
        "medicines": [
            {
                "drugName": "Aspirin C",
                "drugType": "Solid",
                "dose": "1",
                "route": "Oral",
                "quantity": 100,
                "frequency": "1",
                "validityOfDrug": 1,
                "startedDate": 1585032745,
                "endedDate": 158503274512
            }
        ],
        "id": "2_11111",
        "facility": "UPLX-EaglesHosp"
    }
]
```

## Attributes - Prescription_getbypatient

**Prescription Object**
| Attribute | Type | Description | 
| --- | --- | --- | 
| ```consultationId``` | String | HIS/EMR system generated Id | Yes |
| ```patientId``` | String | Blockchain hashed patient identity | Yes |
| ```procedureId``` | String | HIS/EMR system generated Id | Yes |
| ```visitCode``` | String | HIS/EMR system generated visitation code | Yes |
| ```doctorLicenseNo``` | String | Doctor Identification | Yes |
| ```description``` | String | Description of drug (from original packaging etc) | Yes |
| ```medicines``` | Array of Medicine Object | An array of medicine information | Yes |
| ```id``` | String | HIS/EMR system generated Id | Yes |
| ```facility``` | String | Location of hospital/clinic | Yes |

**Medicine Object**
| Attribute | Type | Description | 
| --- | --- | --- | 
| ```drugName``` | String | Name of drug | Yes |
| ```drugType``` | String | Form of drug (liquid, tablet etc.) | Yes |
| ```dose``` | String | Units of dosage | Yes |
| ```route``` | String | Consumption method | Yes |
| ```quantity``` | String | Quantity of drug (based on dose units) | Yes |
| ```frequency``` | String | Frequency of consumption | Yes |
| ```validityOfDrug``` | Long | Number of days  | Yes |
| ```startedDate``` | Long | Timestamp of medicine prescribed date **(Unix Epoch time format)** | No |
| ```endedDate``` | Long | Timestamp of medicine expiry date **(Unix Epoch time format)** | No |

