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
  Key: Authorization
Value: Bearer {your_api_token}

*Change "{your_api_token}" with your api token

Example:
Bearer 9e411c75-e1f0-4b41-9362-e596a36ec587
```

## Attributes
Patient attributes consist of 4 sub-class; **constant**, **variables**, **location** and **social**.

**Constant**
* patientId ```String``` : Patient's unique identifier.
* bloodCode ```String``` : Patient's blood code.
* geneticSyndromes ```String``` : Patient's genetic syndromes.
* allergies ```String``` - Patient's allergies.
* genderOfOrigin ```String``` : Patient's gender of origin.
* createdDate ```Long``` : Date & time patient data is created.

**Variables**
* gender ```String``` : Patient's current changed gender.
* healthCard ```String``` : Patient's health card.
* dietaryRestrictions ```String``` : Patient's dietary restrictions.
* smokingFrequency ```String``` : Patient's smoking frequency.
* alcoholConsumption ``` Unit:String | Value:Double ``` : Patient' alcohol consumption.
* weeklyFitnessHours ```Double``` : Patient's weekly fitness per hours.





