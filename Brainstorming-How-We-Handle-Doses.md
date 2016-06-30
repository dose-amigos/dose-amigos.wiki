Here is a slight alternative to Geoff's suggested design below:

## DoseSeries

### Description

The recipe by which DoseEvents in the series are created.

### Should represent:
* Example 1: Every Sunday and Wednesday at 8pm take 1 capsule baby Aspirin.
* Example 2: Take 1 teaspoon of cure-all 3 times a day with food.
* Example 3: Take 2 puffs from Advair inhaler twice daily.

## DoseEvent

### Description

A specific instance of taking a specific medication (aka one event in a DoseSeries).

### Should represent:

* Example 1: Sunday, 7/3/2016, 8:00pm - take 1 capsule baby Aspirin.
* Example 2: Sunday, 7/3/2016, 12:00pm - take 1 teaspoon of cure-all.
* Example 3: Sunday, 7/3/2016, 7:00pm - take 1 puff from Advair inhaler.

## DoseEventAction

### Description

A user action taken on a single DoseEvent.

### Should represent:

* Example 1: Sunday, 7/3/2016, 8:03pm - DoseEvent1 taken
* Example 2: Sunday, 7/3/2016, 1:00pm - DoseEvent2 missed
* Example 3: Sunday, 7/3/2016, 7:00pm - DoseEvent3 skipped

***


Here is a link to the screen shot: [Dose Page](https://drive.google.com/open?id=0BxGoiSWWuiS_WlM3TlJMWWYzNkU)

My current thought is we have a "DoseSeries" object that contains a linked-list of "DoseEvents" and a "DoseEvent" object contains an array of "Dose" ojects that contain MedID and a boolean for taken/not taken.  When a medication is added, either for one time or part of a series, it just gets added to the DoseSeries list.  The arrows in the dose page on the phone, traverse the linked list.

## DoseSeries
* DoseEvents (Linked List)

## DoseEvent
* Time/Date
* Doses (Array)

## Dose
* MedId/Name
* Taken(boolean)
