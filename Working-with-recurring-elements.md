It's impossible to provide an example of every type of recurrence scenario, so here are a few that represent some common use cases. If you'd like to see a specific example laid out, please [create an issue](https://github.com/rianjs/ical.net/issues).

## How to think about occurrences

If you create an event or an alarm that happens more than once, it typically has a start time, an end time, and some rules about how and when it repeats:

* "Daily, forever"
* "Every other Tuesday until the end of the year"
* "The fourth Thursday of every November"

You then want to _search_ for occurrences of that event during a given time period, which runs the machinery to generate a set of occurrences of that event, and then anything that's outside your search space is discarded.

## Daily, for the month of July

Suppose we want to create an event for July 1, between 07:00 and 08:00 that recurs every day through the end of July:

```csharp
// The first instance of an event taking place on July 1, 2016 between 07:00 and 08:00.
var vEvent = new Event
{
    DtStart = new CalDateTime(DateTime.Parse("2016-07-01T07:00")),
    DtEnd = new CalDateTime(DateTime.Parse("2016-07-01T08:00")),
};

// Recur daily through the end of the day, July 31, 2016
var recurrenceRule = new RecurrencePattern(FrequencyType.Daily, interval: 1)
{
    Until = DateTime.Parse("2016-07-31T11:59:59")
};

vEvent.RecurrenceRules = new List<IRecurrencePattern> {recurrenceRule};
var calendar = new Calendar();
calendar.Events.Add(vEvent);
```

Now let's get the set of the occurrences of this event that take place between July 20 and Aug 5. If we count up the days,  using our fingers and toes, there should be 12.

```csharp
// Count the occurrences between July 20, and Aug 5
var searchStart = DateTime.Parse("2016-07-20");
var searchEnd = DateTime.Parse("2016-08-05");
var occurrences = calendar.GetOccurrences(searchStart, searchEnd);
Assert.AreEqual(12, occurrences.Count);
```

## Every other Tuesday until the end of the year

Suppose we have an event taking place between 07:00 and 08:00 on Tuesday, July 5, and we want it to occur every other Tuesday between July 5, and the end of the year. We want to find the occurrences of this event between January 1, 2010(!) and Dec 31.

```csharp
// An event taking place between 07:00 and 08:00, beginning July 5 (a Tuesday)
var vEvent = new Event
{
    DtStart = new CalDateTime(DateTime.Parse("2016-07-05T07:00")),
    DtEnd = new CalDateTime(DateTime.Parse("2016-07-05T08:00")),
};

// Recurring every other Tuesday until Dec 31
var rrule = new RecurrencePattern(FrequencyType.Weekly, 2)
{
    Until = DateTime.Parse("2016-12-31T11:59:59")
};
vEvent.RecurrenceRules = new List<IRecurrencePattern> { rrule };

// Count every other Tuesday between Jan 1, 2010 and Dec 31. There should be 13 in total
var searchStart = DateTime.Parse("2010-01-01");
var searchEnd = DateTime.Parse("2016-12-31");
var tuesdays = vEvent.GetOccurrences(searchStart, searchEnd);

Assert.AreEqual(13, tuesdays.Count);
```