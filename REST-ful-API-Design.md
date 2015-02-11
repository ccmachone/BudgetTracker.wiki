###API Endpoints (based on discussion of MVP)
* api/register POST/PUT
* api/login POST/PUT (or maybe GET)
* api/user GET, POST/PUT, DELETE -- 
* api/budget GET, POST/PUT, DELETE
* api/envelope GET, POST/PUT, DELETE
* api/transaction GET, POST/PUT, DELETE

###Version 2.0:
* api/goal GET, POST/PUT, DELETE


###CREATE
* POST /transaction
* REQUIRES = a JSON object in request body
* RETURNS = id of newly created object

###READ
* GET /transaction/:id
* REQUIRES = id of an object as request parameter (passed in through the url)
* RETURNS = JSON encoded object

###UPDATE
* PUT /transaction/:id
* REQUIRES = id of an object as request parameter, and JSON object in request body
* RETURNS = 200 response if successful

###DELETE
* DELETE /transaction/:id
* REQUIRES = id of an object as request parameter
* RETURNS = 200 response if successful


