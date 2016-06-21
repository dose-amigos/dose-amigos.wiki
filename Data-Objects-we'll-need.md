# Outstanding Questions / Comments

### UserStatus
I think we need a UserStatus object (or similar).

#### Structure:

        UserStatus {
            AmigoUser
            timeLastDoseTaken,
            timeNextDoseDue
        }

#### Usage:

* At the top of News Feed page, show the time the current user last took meds, time next dose due.
* Amigo list view, show each amigo, and if they are current or missing doses.
* Amigo feed view (I'm thinking clicking an amigo shows a user-specific News Feed view) - show their last/next dose times.
* Echo: "Ask DoseAmigos, how is Steve doing?" -> "Steve last took medicine yesterday. Steve's next dose was due 1 hour ago."

### User-specific Feed
I think we need a way to get DoseEvents for a specific user.

#### API

Something like `/dose-events?userId=12345` to filter events by userId.

#### Usage:
For mobile, clicking a user can show a News Feed for just their status and history.
For Echo, ask about user's activity? Not sure if too much talking here...

### Hyphenate compound words in URLs.

Because spelling errors are annoying in editor. (e.g. dose-events not doseevents)

# Objects

v1 draft

###AuthUser
* authUserId (long)
* userInfo (AmigoUser)
* email (String)
* googleRef (some unique id from google auth)

### AmigoUser
* amigoUserId (long)
* name (String)

## AmigoShareRequest
* shareId (long)
* sharedAmigo (AmigoUser)
* targetUserEmail (String)
* acknowledged (boolean)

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

* /amigousers
  * GET "/{id}" get user with given id
  * POST add new user to the system.
  * PUT "/{id}" updates user information (should we allow this?)
  * DELETE "/{id}" deletes a user from the system (should we allow this?)
  * GET "/{id}/amigos" gets amigos for the user
  * POST "/{id}/amigos/{amigoId}" adds an amigo to the user
  * DELETE "/{id}/amigos/{amigoId}" removes an amigo from the user
  * GET "/{id}/meds" gets meds for the user
  * GET "/{id}/feed" gets a list of cards to display to the user
  * GET "/{id}/schedules" gets a list of schedules for the user.

* /meds
  * GET "/{id}" get a med with given id
  * GET gets meds with query param "query" to search meds with given name
  * POST add a medication for the current user logged in.  Also adds a schedule to the DB
  * GET "/{id}/schedule" gets schedule for given med

* /schedules
  * GET "/{id}" gets a schedule with the given id
  * PUT "/{id}" updates a schedule (dose amount, dose type, time interval, or active).

* /authusers
  * GET "/{id}" gets an auth user 
  * GET "/{id}/sharerequests" gets a list of AmigoSharedRequests targeting the current user.
  * GET "/{id}/amigousers" gets all amigo users associated with this account.
  * POST "/{id}/amigouser" creates an amigo user under this auth user.

* /sharerequests
  * GET "/{id}" get a shared request
  * POST "/{id}" updates a shared request, if acknowledged, amigo relationship is added to feed.