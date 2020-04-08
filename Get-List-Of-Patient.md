## HTTP Request
```
HTTP Request: http://demoapi.uplx.io/api/patient/list
```

## Headers - Authorization
```
Bearer Token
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


