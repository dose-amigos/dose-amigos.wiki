# ChangeLog
* Bobby 6/22/16: Initial thoughts

# Comments/Concerns

### Adding Amigos
Do we want a way of adding new amigos via the Echo?  If so, how should we do the ShareRequest?  

# Echo functions

### Meds
* AddMed ({MedName})
  * Callback with suggestions if we cannot find 
  * Add and request Medicine information (Ask for dose type {DoseType} and dose amount {DoseAmount}).
    * Update newly added Medicine and ask for ScheduledTimes (list of days and times).
* RemoveMed ({MedName})
  * Callback with suggestions if we cannot find med.
  * Delete and let user know of success.
* UpdateMed ({MedName}, {DoseType}, {DoseAmount})
  * Callback with suggestions if we cannot find med.
  * Update and let user know of success

### Schedules
* GetUpcoming
  * Respond with next upcoming doses and times due (possibly in past)
* GetScheduleForMed ({MedName})
  * Callback with suggestions if we cannot find med.
  * Respond with next upcoming dose for given med or mention there's no med if there's not one
* UpdateScheduleForMed ({MedName}, List of Days and Times)
  * Callback with suggestions if we cannot find med.
  * Respond with updated weekly schedule.

### Dose-Events
* GetLatestEvents
  * Respond with latest 5 events for amigos for the auth user on the echo.
* GetLatestEventsForAmigo ({UserName})
  * Respond with latest 5 events for given amigo.

### Record Dose Info
* TakenAllScheduledMeds
  * Respond that you've taken all the meds scheduled
* TakeSpecificMeds (MedNames)
  * Respond that you've taken the meds listed.
* SkipMeds (MedNames)
  * Respond that you've skipped the listed meds (creates a new Dose-Event, doesn't change next scheduled dose for those meds).