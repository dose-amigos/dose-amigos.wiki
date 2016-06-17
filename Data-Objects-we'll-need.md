v1 draft
# Objects

###AuthUser
* userId (long)
* userInfo (AmigoUser)
* googleRef (some unique id from google auth)

### AmigoUser
* userId (long)
* name (String)
* email (String)

### Med
* medId (long)
* User (User)
* rxcui (long)
* name (String)

### Schedule
* schedId (long)
* med (Med)
* doseAmount (int)
* doseUnit (String)
* timeInterval (long)
* firstTaken (Date)
* lastTaken (Date)
* totalAmount (int)
* doseInstructions (String)

### DoseEvent
* user (User)
* Meds (List<Med>)
* timeTaken (Date)
* eventType (String)

### DrugInteraction
* sourceMed (Med)
* interactingMed (Med)
* sourceMedUrl (String)
* interactingMedUrl (String)
* description (String)

# Rest API

### Users
* /users
  * GET "/{id}" get user with given id
  * POST add new user to the system.
  * PUT "/{id}" updates user information (should we allow this?)
  * DELETE "/{id}" deletes a user from the system (should we allow this?)
  * GET "/{id}/amigos" gets amigos for the user
  * POST "/{id}/amigos/{amigoId}" adds an amigo to the user
  * DELETE "/{id}/amigos/{amigoId}" removes an amigo from the user
  * GET "/{id}/meds" gets meds for the user
  * GET "/{id}/feed" gets a list of cards to display to the user

* /meds
  * GET "/{id}" get a med with given id
  * GET gets meds with query param "query" to search meds with given name