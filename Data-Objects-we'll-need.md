# Latest Changes
* Updated AmigoUser to have last/next scheduled doses.
* Updated api to include "/dose-events" which grabs all dose-events the auth user logged in can see
* Changed "/amigo-users/{id}/dose-events" to get events for that particular user.
* Changed the Schedule Object significantly
  * Moved a bunch of properties from Schedule into Med: doseType, doseAmount, totalAmount, lastDoseTaken, nextScheduledDose
  * Created ScheduleDay object to hold information about day of week, hour, minute for weekly schedule.
  * Added List\<ScheduleDay\> to Schedule for weekly schedule for a med.
* Added hyphens to all urls for readability :)

# Comments/Concerns
#### Usage:
For mobile, clicking a user can show a News Feed for just their status and history.
* Handled via the "/amigo-users/{id}/dose-events" call.

For Echo, ask about user's activity? Not sure if too much talking here...
* (Bobby talking) I think I'll create a separate wiki page for Echo intent discussions.

# Objects
v1.1 draft

###AuthUser
* authUserId (long)
* userInfo (AmigoUser)
* email (String)
* googleId (long, comes from google)

### AmigoUser
* amigoUserId (long)
* name (String)
* lastTimeDoseTaken (Date)
* nextTimeDoseScheduled (Date)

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
* doseAmount (int)
* doseUnit (String)
* totalAmount (int)
* doseInstructions (String)
* firstTaken (Date)
* lastDoseTaken (Date)
* nextScheduledDose (Date)
* active (boolean)

### Schedule
* scheduleId (long)
* med (Med)
* weeklySchedule (List<ScheduleDay>)


###ScheduleDay
* scheduleId (long)
* dayOfWeek (String)
* hour (int)
* minute (int)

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

* /dose-events
  * GET gets all dose-events by all amigos this auth user has access to.

* /amigo-users
  * GET "/{id}" get user with given id
  * POST add new user to the system.
  * PUT "/{id}" updates user information (should we allow this?)
  * DELETE "/{id}" deletes a user from the system (should we allow this?)
  * GET "/{id}/amigos" gets amigos for the user
  * POST "/{id}/amigos/{amigoId}" adds an amigo to the user
  * DELETE "/{id}/amigos/{amigoId}" removes an amigo from the user
  * GET "/{id}/meds" gets meds for the user
  * GET "/{id}/dose-events" gets a list of dose-events done by given amigo.
  * GET "/{id}/schedules" gets a list of schedules for the user.

* /meds
  * GET "/{id}" get a med with given id
  * GET gets meds with query param "query" to search meds with given name
  * POST add a medication for the current user logged in.  Also adds a schedule to the DB
  * GET "/{id}/schedule" gets schedule for given med

* /schedules
  * GET "/{id}" gets a schedule with the given id
  * PUT "/{id}" updates a schedule (dose amount, dose type, time interval, or active).

* /auth-users
  * GET "/{id}" gets an auth user 
  * GET "/{id}/sharerequests" gets a list of AmigoSharedRequests targeting the current user.
  * GET "/{id}/amigousers" gets all amigo users associated with this account.
  * POST "/{id}/amigousers" creates an amigo user under this auth user.

* /share-requests
  * GET "/{id}" get a shared request
  * POST "/{id}" updates a shared request, if acknowledged, amigo relationship is added to feed.