## Extract a range of calendar events from a calendar

```csharp
var relevantEvents = bigCalendar.GetOccurrences(start, end)
    .Select(o => o.Source)
    .Cast<Event>()
    .Distinct()
    .ToList();

var smallerCalendar = new Calendar();

// This will be an AddRange() in the future...
foreach (var relevantEvent in relevantEvents)
{
    smallerCalendar.Events.Add(relevantEvent);
}
```

## Working with sets of events

The easiest way to do this is to [create a `HashSet<Event>` for each collection, and do set comparisons](https://msdn.microsoft.com/en-us/library/bb359438(v=vs.110).aspx).

Suppose `oldCollection` contains some number of `Event`s. `newCollection` contains all of the `Event`s in `oldCollection`, plus a few more. You want to find the new events that have been added:

```csharp
var completeSet = new HashSet<Event>();
completeSet.UnionWith(newCollection);
completeSet.ExceptWith(oldCollection);
```

This will leave you with only the `Event`s that have been added since `oldCollection` was written down.