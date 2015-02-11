###API Endpoints (based on discussion of MVP)
* api/register POST/PUT
* api/login POST/PUT (or maybe GET)
* api/user GET, POST/PUT, DELETE -- 
* api/budget GET, POST/PUT, DELETE
* api/envelope GET, POST/PUT, DELETE
* api/transaction GET, POST/PUT, DELETE

###Version 2.0:
* api/goal GET, POST/PUT, DELETE


#Endpoints

##Transactions 

###CREATE

* POST /transaction
* Requires a JSON transaciton object in request body
* Returns id of newly created object


