## HTTP Request
```
HTTP Request: 
http://demoapi.uplx.io/api/prescription/create

```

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
  "prescription": {
    "id": "2_11111",
    "consultationId": "11111",
    "patientId": "string",
    "procedureId": "string",
    "visitCode": "string",
    "doctorLicenseNo": "string",
    "description": "string",
    "medicines": [
    	{
    		"drugName": "xxx",
    		"drugType": "xxxxxx",
    		"dose": "1",
    		"route": "sssss",
    		"quantity": 100,
    		"frequency": "1",
    		"validityOfDrug": 1,
    		"startedDate": 1585032745,
    		"endedDate": 158503274512
    	}
	]
  },
   "ICPassport": "B123443222",
  "dateOfBirth": 1585032745
}
```

## Attributes - Prescription_getbypatient
| Attribute | Type | Description | 
| --- | --- | --- | 
| ```prescription``` | Hash of Patient Object | Hash describes the patient information. | Yes |
| ```ICPassport``` | String | The type of the response return. Example: CreatePatient | No |
| ```dateOfBirth``` | String | The type of the response return. Example: CreatePatient | No |

**Prescription Object**
| Attribute | Type | Description | 
| --- | --- | --- | 
| ```id``` | String or Null | HIS/EMR system generated Id | Yes |
| ```consultationId``` | String | HIS/EMR system generated Id | Yes |
| ```patientId``` | String | Blockchain hashed patient identity | Yes |
| ```procedureId``` | String | HIS/EMR system generated Id | Yes |
| ```visitCode``` | String | HIS/EMR system generated visitation code | Yes |
| ```doctorLicenseNo``` | String | Doctor Identification | Yes |
| ```description``` | String | Description of drug (from original packaging etc) | Yes |
| ```medicines``` | Array of Medicine Object | An array of medicine information | Yes |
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


