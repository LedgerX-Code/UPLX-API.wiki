## HTTP Request
```
HTTP Request: https://localhost:44322/api/prescription/details?icPassport=Param1&dob=Param2


PARAMS
Param1: icPassport (Patient's IC or passport)
Param2: dob (Patient's date of birth)

Example: 
https://localhost:44322/api/prescription/details?icPassport=B123443222&dob=1585032745
```

## Headers - Authorization
```
Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjODczNDBhNS1lODBiLTQzOTEtOTA3Zi0xM2M5M2FiMWVkZWUiLCJqdGkiOiJmMDUxZTI0Yi1lMTYyLTQ4NzAtODQ0MS0xOGJhY2FhMzk4MjciLCJpYXQiOiIxOS8zLzIwMjAgMjowNTo1OCBBTSIsInNpZCI6ImVkYjE4YzYxLTA1ZjMtNDkzMS05MzQzLTIwYzMzZGRjOTAxZSIsImF6cCI6IjRBMTQzOThELTA0N0MtNDc0NC05OUU2LURGMkY5RTc2MEUyRCIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3MvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvcm9sZSI6IkEkVVBYTCIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL25hbWUiOiJjODczNDBhNS1lODBiLTQzOTEtOTA3Zi0xM2M5M2FiMWVkZWUiLCJuYmYiOjE1ODQ1ODM1NTgsImV4cCI6MTYxNjExOTU1NSwiaXNzIjoiVVBMWC5BUEkiLCJhdWQiOiJVUExYIEFQSSJ9.rEd_UtMZC519G2dZVD1CZJgJ_bdF6RBmh982lB0wI4ABearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJjODczNDBhNS1lODBiLTQzOTEtOTA3Zi0xM2M5M2FiMWVkZWUiLCJqdGkiOiJmMDUxZTI0Yi1lMTYyLTQ4NzAtODQ0MS0xOGJhY2FhMzk4MjciLCJpYXQiOiIxOS8zLzIwMjAgMjowNTo1OCBBTSIsInNpZCI6ImVkYjE4YzYxLTA1ZjMtNDkzMS05MzQzLTIwYzMzZGRjOTAxZSIsImF6cCI6IjRBMTQzOThELTA0N0MtNDc0NC05OUU2LURGMkY5RTc2MEUyRCIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3MvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvcm9sZSI6IkEkVVBYTCIsImh0dHA6Ly9zY2hlbWFzLnhtbHNvYXAub3JnL3dzLzIwMDUvMDUvaWRlbnRpdHkvY2xhaW1zL25hbWUiOiJjODczNDBhNS1lODBiLTQzOTEtOTA3Zi0xM2M5M2FiMWVkZWUiLCJuYmYiOjE1ODQ1ODM1NTgsImV4cCI6MTYxNjExOTU1NSwiaXNzIjoiVVBMWC5BUEkiLCJhdWQiOiJVUExYIEFQSSJ9.rEd_UtMZC519G2dZVD1CZJgJ_bdF6RBmh982lB0wI4A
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


