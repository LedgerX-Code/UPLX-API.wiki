## HTTP Request
```
HTTP Request: 
http://demoapi.uplx.io/api/issue/create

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
  "issue": {
      "issueId": "string",
      "issueType": "string",
      "title": "string",
      "visitType": "string",
      "visitCode": "string",
      "consultationId": "string",
      "issueDate": 0,
      "beginDate": 0,
      "endDate": 0,
      "occurrence": "string",
      "referredBy": "string",
      "remarks": "string",
      "outCome": "string"
  },
   "ICPassport": "B123443222",
  "dateOfBirth": 1585032745
}
```


