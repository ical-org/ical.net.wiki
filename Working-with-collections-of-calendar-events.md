## Extract a range of calendar events from a calendar

```csharp
var relevantEvents = bigCalendar.GetOccurrences(start, end)
    .Select(o => o.Source)
    .Cast<CalendarEvent>()
    .Distinct()
    .ToList();

var smallerCalendar = new Calendar();
smallerCalendar.Events.AddRange(relevantEvent);
```

Incidentally, if you need to do something like this in your application, you may wish to read the [concurrency page](https://github.com/ical-org/ical.net/wiki/Concurrency-scenarios-and-PLINQ) for information on how to spread the work across all your CPU cores.

## Working with sets of events

The easiest way to do this is to [create a `HashSet<CalendarEvent>` for each collection, and do set comparisons](https://msdn.microsoft.com/en-us/library/bb359438(v=vs.110).aspx).

Suppose `oldCollection` contains some number of `CalendarEvent`s. `newCollection` contains all of the `CalendarEvent`s in `oldCollection`, plus a few more. You want to find the new events that have been added:

```csharp
var completeSet = new HashSet<CollectionEvent>();
completeSet.UnionWith(newCollection);  // Add the new events
completeSet.ExceptWith(oldCollection); // Subtract the old
```

This will leave you with only the `CalendarEvent`s that have been added since `oldCollection` was written down.
