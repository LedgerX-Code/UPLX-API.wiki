## HTTP Request
```
HTTP Request: 
http://demoapi.uplx.io/api/consultation/details?icPassport=Param1&dob=Param2

PARAMS
Param1: icPassport (Patient's IC or passport)
Param2: dob (Patient's date of birth)

Example: 
http://demoapi.uplx.io/api/consultation/details?icPassport=B123443222&dob=1585032745
```

## Headers - Authorization
```
Bearer {your_api_token}

*Change "{your_api_token}" with your api token

Example:
Bearer 9e411c75-e1f0-4b41-9362-e596a36ec587
```

## Body - Raw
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


