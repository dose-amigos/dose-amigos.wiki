Here is a link to the screen shot: [Dose Page](https://drive.google.com/open?id=0BxGoiSWWuiS_WlM3TlJMWWYzNkU)

My current thought is we have a "DoseSeries" object that contains a linked-list of "DoseEvents" and a "DoseEvent" object contains an array of "Dose" ojects that contain MedID and a boolean for taken/not taken.

## DoseSeries
* DoseEvents (Linked List)

## DoseEvent
* Time/Date
* Doses (Arrya)

## Dose
* MedId/Name
* Taken(boolean)
