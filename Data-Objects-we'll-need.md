# Latest Changes

### July 21, 2016
* Updating PUT for DoseEvents to not include Id, take in list in body.

### July 18, 2016
* Removing /auth-users endpoint, not needed.
* Adding post for new amigos for an auth user.
* Updating query params for dose-events.

### July 17, 2016
* Adds GET /feed-events to REST API section.
* Refines "/share-requests" API.
* Removed POST on med.
* Added POST on DoseSeries, which also adds a med.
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

### AmigoShareRequest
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
  * PUT (Body=List\<DoseEvent\>) updates a dose event with new action/actionTime, ignores other fields as they cannot change once set.

* /amigo-users
  * GET "/{id}" get user with given id
  * GET "/current" gets the current user associated with the auth user.
  * POST (Body=AmigoUser) adds a new amigo user under the current auth user.
  * PUT (Body=AmigoUser) "/{id}" updates user information
  * DELETE "/{id}" deletes a user from the system
  * GET "/{id}/meds" gets meds for the user
  * GET "/{id}/dose-events" gets a list of dose-events done by given amigo.
    * query params: "startAt"=time to start at, "dir"= 'next' to forward in time or 'prev' to go back in time
  * GET "/{id}/dose-series" gets a list of dose series for the user.

* /meds
  * GET "/{id}" get a med with given id
  * GET gets meds for amigo associated with AuthUser.
    *  query params: "query"= to search meds with given name.
  * GET "/{id}/schedule" gets schedule for given med

* /dose-series
  * GET "/{id}" gets a schedule with the given id
  * POST (Body=DoseSeries) saves a new dose series and new med associated with it.  
  * PUT (Body=DoseSeries) "/{id}" updates a schedule (dose amount, dose type, time interval, or active).

* /share-requests
  * GET get all shared requests for the current user to accept or reject.
  * PUT "/{id}" (Body=ShareRequest) updates a shared request, if acknowledged, amigo relationship is added to feed.
  * POST (Body=ShareRequest) create a shared request. If no amigo user is passed in, we assume you're sharing your own amigo.  