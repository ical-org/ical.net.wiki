When constructing a `Calendar`, you may wish to give it a time zone. The `ITimeZone` interface is implemented by the `VTimeZone` object.

Behind the scenes, time zone oeprations use NodaTime to do the heavy lifting for date/time conversions, and any time zone string that NodaTime supports will work.

```csharp
var calendar = new Calendar();
calendar.AddTimeZone(new VTimeZone("America/New_York"));
```