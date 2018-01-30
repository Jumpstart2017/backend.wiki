# API

## POST Methods

### 1. Register

Function Name : register()  
Request Type : POST  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/register  
Deployed to Firebase Cloud Functions [o]  
Logged Properly [o]  
Writes to DB [o]  
Status : 200 OK  
Data Format :  
```
{  
	"firstName" : "Eve",
	"lastName" : "Hey",
	"email" : "ehey@smu.edu",
	"password" : "pass"
}
```

### 2. Login

Function Name : login()  
Request Type : POST  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/login  
Deployed to Firebase Cloud Functions [o]  
Logged Properly [o]  
Writes to DB [-]  
Status : 200 OK  
Data Format :  
```
{
	"email": "kgueenan@smu.edu",
	"password": "thankyouforyourservice"
}
```