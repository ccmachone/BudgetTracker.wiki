#Endpoints

All database models have these 4 endpoints (Create, Read, Update, Delete). The model 'transaction' is used in the examples below, but any of the other models (budget, envelope) can be substituted.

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


