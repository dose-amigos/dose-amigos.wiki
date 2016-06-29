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
