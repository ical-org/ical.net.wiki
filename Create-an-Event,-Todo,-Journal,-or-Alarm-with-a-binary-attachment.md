RFC 5545 [allows for attachments](https://tools.ietf.org/html/rfc5545#section-3.8.1.1) on several calendar components.

| RFC 5445 | ical.net  |
|----------|-----------|
| VALARM   | `Alarm`   |
| VEVENT   | `Event`   |
| VTODO    | `Todo`    |
| VJOURNAL | `Journal` |

## Creating the calendar component

Suppose you have `SomeObject`:
```csharp
public class SomeObject
{
    public List<string> TheList { get; }
    public int TheNumber { get; }
    public ISet<string> TheSet { get; }

    public SomeObject(List<string> theList, int theNumber, IEnumerable<string> theSet)
    {
        TheList = theList;
        TheNumber = theNumber;
        TheSet = new HashSet<string>(theSet);
    }
}
```

And you've serialized an instance of it to JSON:

```csharp
var collection = new List<string>
{
    "Foo", "Bar", "Baz", "Foo", "Bar", "Baz", "Foo", "Bar", "Baz",
    "Foo", "Bar","Baz", "Foo", "Bar", "Baz", "Foo", "Bar", "Baz",
};

var theObject = new SomeObject(thisList: collection, theNumber: 42, theSet: collection);
var serialized = JsonConvert.SerializeObject(theObject);  //JSON.net
```

And you want to attach it to an instance of an `Event` object:

```csharp
var asBytes = Encoding.UTF8.GetBytes(serialized);
var attachment = new Attachment
{
    Data = asBytes,
    ValueEncoding = Encoding.UTF8,
};

var calendar = new Calendar();
var vEvent = new Event
{
    DtStart = new CalDateTime(DateTime.Parse("2016-07-23T07:00:00-04:00")),
    DtEnd = new CalDateTime(DateTime.Parse("2016-07-23T08:00:00-04:00")),
};
vEvent.Attachments = new List<IAttachment> { attachment };
calendar.Events.Add(vEvent);
```

## Consuming the calendar component

Building off the example above, you can get the string content back out by doing the reverse:

```csharp
var unserializedAttachment = calendar
    .Events
    .First()
    .Attachments
    .Select(a => Encoding.UTF8.GetString(a.Data))
    .First();
```