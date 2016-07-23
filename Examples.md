### Create a calendar with a recurring event

```csharp
var now = DateTime.Now;
var later = now.AddHours(1);

//Repeat daily for 5 days
var rrule = new RecurrencePattern(FrequencyType.Daily, 1) { Count = 5 };

var e = new Event
{
    DtStart = new CalDateTime(now),
    DtEnd = new CalDateTime(later),
    RecurrenceRules = new List<IRecurrencePattern> { rrule },
};
```

### Serialize a calendar containing an event to an ics string

Continuing with the Event above, this is how you would serialize it to string.

```csharp
// e is the Event from the aboc
var calendar = new Calendar();
calendar.Events.Add(e);

var serializer = new CalendarSerializer(new SerializationContext());
var serializedCalendar = serializer.SerializeToString(calendar);
```

Output:

```
BEGIN: VCALENDAR
VERSION:2.0
PRODID: -//github.com/rianjs/ical.net//NONSGML ical.net 2.1//EN
BEGIN:VEVENT
DTEND:20160704T172520
DTSTAMP:20160704T162520
DTSTART:20160704T162520
RRULE:FREQ=DAILY;COUNT=5
SEQUENCE: 0
UID: f4693a88-0a57-4761-b949-8822b8a507d2
END:VEVENT
END:VCALENDAR
```

### Deserialize an ics file

It's somewhat unusual for an ics file to have more than one VCALENDAR within it, but it is allowed. Due to the container-like capabilities of an ics file, loading one produces a `CalendarCollection` instead of a single `Calendar`. In most use cases, there will only be one `Calendar` within that collection.

```csharp
var calendarCollection = Calendar.LoadFromFile(@"path\to\file.ics");

//A VCALENDAR may contain many VEVENTs, so get the first calendar's first event
var firstEvent = calendarCollection
    .First()
    .Events
    .First();
```