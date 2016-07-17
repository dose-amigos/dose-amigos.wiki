# Latest Changes

### July 17, 2016
* Adds GET /feed-events to REST API section.
* Refines "/share-requests" API.
* Adding a "NewMedForm" object for posting
* Updating POST on med.
* Cleaning up other urls that don't make sense anymore.
* Adding Body types to all POST/PUT commands.

### July 1, 2016
* Adding new FeedEvent object
* Updating DoseEvent to be specific case
* Adding new DoseSeries Event
* Removing ScheduleDay in favor of DoseSeries

### June 22, 2016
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

### DoseSeries
* seriesId (long)
* Med (med)
* daysOfWeek (List\<Integer\>)
* timesOfDay (List\<Date\>) (Note that this is based off of the first day meds were taken)

### NewMedForm
* med (Med)
* doseSeries (DoseSeries)

### DoseEvent
These will be generated weekly with null actions/actionDateTime once a week based off the series for a given med if the med is still active.

As a note, we don't update an event with an action of MISSED event until a cronjob that runs every 15 minutes detects no action on an event that was scheduled for beyond 15 minutes of the scheduledDateTime.

* doseEventId (long)
* med (Med)
* scheduledDateTime (Date)
* actionDateTime (Date)
* action (Enum: TAKEN, SKIPPED, MISSED)

### FeedEvent
As a note, we generate these on either doseEvents being updated in mass if a user took all medication scheduled at the time, or during the cronjob that detects missed events for DoseEvents.

When retrieved from the DB, we group them together by action/actionDateTime for ease of use for the client.
For example, if a user took 4 medications at 8PM on Monday, we store 4 feedEvents in the db per med, but pass in 1 event for all 4 since they have the same action around the same time.

* feedEventId (long)
* user (User)
* Meds (List\<Med\>)
* actionDateTime (Date)
* action (String)

### DrugInteraction
* sourceMed (Med)
* interactingMed (Med)
* sourceMedUrl (String)
* interactingMedUrl (String)
* description (String)

# Rest API

* /feed-events
  * GET gets all recent feed-events for all amigos to list in the News Feed for the current user.

* /dose-events
  * GET gets all dose-events by all amigos this auth user has access to.
  * PUT (Body=DoseEvent) "/{id}" updates a dose event with new action/actionTime, ignores other fields as they cannot change once set.

* /amigo-users
  * GET "/{id}" get user with given id
  * PUT (Body=AmigoUser) "/{id}" updates user information
  * DELETE "/{id}" deletes a user from the system
  * GET "/{id}/amigos" gets amigos for the user
  * DELETE "/{id}/amigos/{amigoId}" removes an amigo from the user
  * GET "/{id}/meds" gets meds for the user
  * GET "/{id}/dose-events" gets a list of dose-events done by given amigo.
  * GET "/{id}/schedules" gets a list of schedules for the user.

* /meds
  * GET "/{id}" get a med with given id
  * GET gets meds for amigo associated with AuthUser. With query param "query" to search meds with given name.
  * POST (Body=NewMedForm) add a medication and Dose Series for that medication for the current user logged in.
  * GET "/{id}/schedule" gets schedule for given med

* /dose-series
  * GET "/{id}" gets a schedule with the given id
  * PUT (Body=DoseSeries) "/{id}" updates a schedule (dose amount, dose type, time interval, or active).

* /auth-users
  * GET "/{id}" gets an auth user 
  * GET "/{id}/sharerequests" gets a list of AmigoSharedRequests targeting the current user.
  * GET "/{id}/amigousers" gets all amigo users associated with this account.
  * POST (Body=AmigoUser) "/{id}/amigousers" creates an amigo user under this auth user.

* /share-requests
  * GET get all shared requests for the current user to accept or reject.
  * PUT "/{id}" updates a shared request, if acknowledged, amigo relationship is added to feed.
  * POST (Body=ShareRequest) create a shared request. We only need the targetUserEmail property, the others will be ignored and instead populated on the server based on who did the call.