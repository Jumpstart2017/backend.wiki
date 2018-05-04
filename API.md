# API

### 1. Register

Request Type : POST  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/register  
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
 
Request Type : POST  
Description : Logs in the user with given credential  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/login  
Data Format :  
```
{
	"email": "kgueenan@smu.edu",
	"password": "thankyouforyourservice"
}
```

### 3. Log Out

### 4. Create Project

Request Type : POST  
Description : Creates a new project under the current user with input provided  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/createProject  
Data Format :  
```
{
	"title" : "P4",
	"deadline" : "2012-07-22",
	"type" : 1,
	"uid" : "5KpO5Zqbn4O1U28BItrm89c7UJn2"
}
```  
  
### 5. Create Subproject

Request Type : POST  
Description : Creates a new subproject under set project with input provided  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/createSubproject  
Data Format :  
```
{
	"title" : "Sub2",
	"deadline" : "2032-07-22",
	"pid" : "-L8j7ZYZu7b9mVPXf0Vo"
}
```  

### 6. Create Task

Request Type : POST  
Description : Creates a new task under set subproject with input provided  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/createTask  
Data Format :  
```
{
	"title" : "Task2",
	"deadline" : "2032-07-22",
	"spid" : "-L8jCkT6l4FZx924urWL"
}
```  

### 7. Get Project

Request Type : POST  
Description : Get all of the projects that belongs to a user  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/getprojects  
Data Format :  
```
{
	"uid" : "5KpO5Zqbn4O1U28BItrm89c7UJn2"
}
```  

### 8. Get Project By Id
Request Type : POST  
Description : Get individual projects according by Project id  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/getprojectbyid2  
Data Format :  
```
{
	"pid" : "-L8jCkT6l4FZx924urWL"
}
```  

### 9. Get Videos

Request Type : GET  
Description : Get All of the videos  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/getvideos  

### 10. Get Subproject By Id
Request Type : POST  
Description : Get individual subprojects according by subroject id  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/getsubprojectbyid2  
Data Format :  
```
{
	"spid" : "-L9vA19ha8wZ5SLnEp3i"
}
```  

### 11. Get Tasks by Id
Request Type : POST  
Description : Get individual tasks according by task id  
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/gettaskbyid     
Data Format :  
```
{
	"tid" : "-Lzvb14ha_nEi3xk"
}
```  

### 12. Get Global Tasks
Request Type : POST  
Description : Get individual tasks according by user id   
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/getglobaltasks   
Data Format :  
```
{
	"uid" : "5KpO5Zqbn4O1U28BItrm89c7UJn2"
}
```  

### 13. Update Task
Request Type : PUT  
Description : Changes a task's status to completed   
URL : https://us-central1-jumpstart-f48ac.cloudfunctions.net/getglobaltasks   
Data Format :  
```
{
	"tid" : "-Lzvb14ha_nEi3xk"
}
```  

