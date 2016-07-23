ical.net should work properly with PLINQ in concurrency scenarios.

This is a shameless copy and paste of a unit test. If you're familiar with LINQ, you can typically start your lambda chain with an `.AsParallel`, and ical.net will do the right thing. Here's a trivial example:

```csharp
public void ConcurrentDeserialization_Test()
{
    var calendars = new List<string>
    {
        IcsFiles.DailyCount2,
        IcsFiles.DailyInterval2,
        IcsFiles.DailyByDay1,
        IcsFiles.RecurrenceDates1,
        IcsFiles.DailyByHourMinute1,
    };

    var deserializedCalendars = calendars.AsParallel().SelectMany(c =>
    {
        IICalendarCollection calendar;
        using (var reader = new StringReader(c))
        {
            calendar = Calendar.LoadFromStream(reader);
        }
        // ...you could do something like computing some recurrences...
        return calendar;
    });

    var materialized = deserializedCalendars.ToList();
    Assert.AreEqual(5, materialized.Count);
}
```

## Historical note about thread-safety

dday.ical had some bad behaviors around `SerializationContext`s. Those bugs should be fixed. ical.net tries to avoid doing dumb things with respect to not-thread-safe caching. If you find a bug, please [create an issue](https://github.com/rianjs/ical.net/issues) (preferably with a repro example) so I can fix it.