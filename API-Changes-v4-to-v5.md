This file was generated with the **api-tool** of [ApiTools.NuGetDiff Repository](https://github.com/mattleibow/Mono.ApiTools.NuGetDiff)

# API diff: Ical.Net.dll

## Ical.Net.dll

> Assembly Version Changed: 5.0.0-daily.3 vs 4.3.1

### Namespace Ical.Net

#### Type Changed: Ical.Net.Calendar

Removed properties:

```csharp
public virtual RecurrenceEvaluationModeType RecurrenceEvaluationMode { get; set; }
public virtual RecurrenceRestrictionType RecurrenceRestriction { get; set; }
```

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public void Dispose ();

[Obsolete ("This method is no longer supported.  Use GetOccurrences() instead.")]
public void Evaluate<T> (DataTypes.IDateTime fromDate, DataTypes.IDateTime toDate);

[Obsolete ("This method is no longer supported.  Use GetOccurrences() instead.")]
public void Evaluate (DataTypes.IDateTime fromDate, DataTypes.IDateTime toDate);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime startTime, System.DateTime endTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime startTime, System.DateTime endTime);
```

Added methods:

```csharp
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime? startTime, System.DateTime? endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (System.DateTime? startTime, System.DateTime? endTime);
```


#### Type Changed: Ical.Net.CalendarCollection

Removed methods:

```csharp
public void ClearEvaluation ();
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime dt);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime dt);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime dt);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime dt);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime startTime, System.DateTime endTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime startTime, System.DateTime endTime);
```

Added methods:

```csharp
public System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime? startTime, System.DateTime? endTime);
public System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (System.DateTime? startTime, System.DateTime? endTime);
```


#### Type Changed: Ical.Net.CalendarExtensions

Removed method:

```csharp
public static int GetIso8601WeekOfYear (this System.Globalization.Calendar calendar, System.DateTime time, System.Globalization.CalendarWeekRule rule, System.DayOfWeek firstDayOfWeek);
```

Added methods:

```csharp
public static int GetIso8601WeekOfYear (this System.Globalization.Calendar calendar, System.DateTime time, System.DayOfWeek firstDayOfWeek);
public static int GetIso8601WeeksInYear (this System.Globalization.Calendar calendar, int year, System.DayOfWeek firstDayOfWeek);
public static int GetIso8601YearOfWeek (this System.Globalization.Calendar calendar, System.DateTime time, System.DayOfWeek firstDayOfWeek);
```


#### Type Changed: Ical.Net.CalendarObjectBase

Modified constructors:

```diff
-public CalendarObjectBase ()
+protected CalendarObjectBase ()
```

Modified methods:

```diff
-public virtual void CopyFrom (ICopyable c)
+public virtual void CopyFrom (ICopyable obj)
```


#### Type Changed: Ical.Net.CalendarObjectList

Removed constructor:

```csharp
public CalendarObjectList (ICalendarObject parent);
```

Added constructor:

```csharp
public CalendarObjectList ();
```


#### Type Changed: Ical.Net.FrequencyOccurrence

Removed value:

```csharp
None = -2147483648,
```


#### Type Changed: Ical.Net.IGetOccurrences

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime startTime, System.DateTime endTime);
```

Added methods:

```csharp
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (System.DateTime? startTime, System.DateTime? endTime);
```


#### Type Changed: Ical.Net.IGetOccurrencesTyped

Removed methods:

```csharp
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime startTime, System.DateTime endTime);
```

Added methods:

```csharp
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime? startTime, System.DateTime? endTime);
```


#### Type Changed: Ical.Net.VTimeZoneInfo

Modified properties:

```diff
-public virtual System.Collections.Generic.IList<DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public virtual DataTypes.ExceptionDates ExceptionDates { get; set; }
-public virtual System.Collections.Generic.IList<DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public virtual DataTypes.RecurrenceDates RecurrenceDates { get; set; }
```

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime dt);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime startTime, System.DateTime endTime);
```

Added methods:

```csharp
public override int GetHashCode ();
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime startTime, DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (System.DateTime? startTime, System.DateTime? endTime);
```


#### Removed Type Ical.Net.RecurrenceEvaluationModeType
#### Removed Type Ical.Net.RecurrenceRestrictionType

### Namespace Ical.Net.CalendarComponents

#### Type Changed: Ical.Net.CalendarComponents.Alarm

Removed property:

```csharp
protected virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> Occurrences { get; set; }
```

Modified properties:

```diff
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration Duration { get; set; }
```

Removed method:

```csharp
protected virtual void AddRepeatedItems ();
```


#### Type Changed: Ical.Net.CalendarComponents.CalendarEvent

Removed property:

```csharp
public override Ical.Net.DataTypes.IDateTime DtStart { get; set; }
```

Modified properties:

```diff
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration? Duration { get; set; }
 public ---virtual--- Ical.Net.DataTypes.GeographicLocation GeographicLocation { get; set; }
 public virtual bool IsAllDay { get; ---set;--- }
 public ---virtual--- string Location { get; set; }
 public ---virtual--- string Status { get; set; }
 public ---virtual--- string Transparency { get; set; }
```

Removed methods:

```csharp
public virtual bool OccursAt (Ical.Net.DataTypes.IDateTime dateTime);
public virtual bool OccursOn (Ical.Net.DataTypes.IDateTime dateTime);
protected override void OnDeserialized (System.Runtime.Serialization.StreamingContext context);
```


#### Type Changed: Ical.Net.CalendarComponents.IRecurrable

Modified properties:

```diff
-public abstract System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public abstract Ical.Net.DataTypes.ExceptionDates ExceptionDates { get; set; }
-public abstract System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public abstract Ical.Net.DataTypes.RecurrenceDates RecurrenceDates { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.RecurringComponent

Modified properties:

```diff
-public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public virtual Ical.Net.DataTypes.ExceptionDates ExceptionDates { get; set; }
-public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public virtual Ical.Net.DataTypes.RecurrenceDates RecurrenceDates { get; set; }
```

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.IDateTime dt);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime dt);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.IDateTime startTime, Ical.Net.DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime startTime, System.DateTime endTime);
```

Added methods:

```csharp
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.IDateTime startTime, Ical.Net.DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime? startTime, System.DateTime? endTime);
```


#### Type Changed: Ical.Net.CalendarComponents.Todo

Removed property:

```csharp
public override Ical.Net.DataTypes.IDateTime DtStart { get; set; }
```

Modified properties:

```diff
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration? Duration { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.VTimeZone

Modified methods:

```diff
-public VTimeZone FromDateTimeZone (string tzId, System.DateTime earlistDateTimeToSupport, bool includeHistoricalData)
+public VTimeZone FromDateTimeZone (string tzId, System.DateTime earliestDateTimeToSupport, bool includeHistoricalData)
-public VTimeZone FromLocalTimeZone (System.DateTime earlistDateTimeToSupport, bool includeHistoricalData)
+public VTimeZone FromLocalTimeZone (System.DateTime earliestDateTimeToSupport, bool includeHistoricalData)
-public VTimeZone FromSystemTimeZone (System.TimeZoneInfo tzinfo, System.DateTime earlistDateTimeToSupport, bool includeHistoricalData)
+public VTimeZone FromSystemTimeZone (System.TimeZoneInfo tzinfo, System.DateTime earliestDateTimeToSupport, bool includeHistoricalData)
```



### Namespace Ical.Net.DataTypes

#### Type Changed: Ical.Net.DataTypes.CalDateTime

Removed constructors:

```csharp
public CalDateTime (System.DateTime value);
public CalDateTime (string value);
public CalDateTime (System.DateTime value, string tzId);
public CalDateTime (int year, int month, int day, string tzId);
public CalDateTime (int year, int month, int day, int hour, int minute, int second);
public CalDateTime (int year, int month, int day, int hour, int minute, int second, string tzId, Ical.Net.Calendar cal);
```

Modified constructors:

```diff
-public CalDateTime (int year, int month, int day, int hour, int minute, int second, string tzId = "NULL")
+public CalDateTime (int year, int month, int day, int hour, int minute, int second, string tzId)
```

Added constructors:

```csharp
public CalDateTime (System.DateOnly date);
public CalDateTime (System.DateTime value, bool hasTime);
public CalDateTime (string value, string tzId);
public CalDateTime (System.DateOnly date, System.TimeOnly? time, string tzId);
public CalDateTime (System.DateTime value, string tzId, bool hasTime);
```

Added field:

```csharp
public static const string UtcTzId = "UTC";
```

Removed properties:

```csharp
public virtual System.DateTimeOffset AsDateTimeOffset { get; }
public virtual System.DateTime AsSystemLocal { get; }
public virtual bool HasDate { get; set; }
public virtual int Millisecond { get; }
public virtual long Ticks { get; }
public System.TimeSpan TimeOfDay { get; }
```

Modified properties:

```diff
-public virtual final System.DateTime Date { get; }
+public virtual final System.DateOnly Date { get; }
 public virtual final bool HasTime { get; ---set;--- }
 public virtual final string TzId { get; ---set;--- }
 public virtual final System.DateTime Value { get; ---set;--- }
```

Added properties:

```csharp
public virtual bool IsFloating { get; }
public virtual System.TimeOnly? Time { get; }
public static CalDateTime UtcNow { get; }
```

Removed methods:

```csharp
public virtual IDateTime Add (System.TimeSpan ts);
public virtual IDateTime AddMilliseconds (int milliseconds);
public virtual IDateTime AddTicks (long ticks);
public virtual System.TimeSpan Subtract (IDateTime dt);
public virtual IDateTime Subtract (System.TimeSpan ts);
public virtual IDateTime ToTimeZone (string tzId);
public static IDateTime op_Addition (CalDateTime left, System.TimeSpan right);
public static System.TimeSpan op_Subtraction (CalDateTime left, IDateTime right);
public static IDateTime op_Subtraction (CalDateTime left, System.TimeSpan right);
```

Modified methods:

```diff
-public override bool Equals (object other)
+public override bool Equals (object obj)
```

Added methods:

```csharp
public virtual IDateTime Add (Duration d);
public virtual Duration Subtract (IDateTime dt);
public virtual System.TimeSpan SubtractExact (IDateTime dt);
public CalDateTime ToTimeZone (string otherTzId);
```


#### Type Changed: Ical.Net.DataTypes.IDateTime

Removed properties:

```csharp
public virtual System.DateTimeOffset AsDateTimeOffset { get; }
public virtual System.DateTime AsSystemLocal { get; }
public virtual bool HasDate { get; set; }
public virtual int Millisecond { get; }
public virtual long Ticks { get; }
```

Modified properties:

```diff
-public abstract System.DateTime Date { get; }
+public abstract System.DateOnly Date { get; }
 public abstract bool HasTime { get; ---set;--- }
 public abstract string TzId { get; ---set;--- }
 public abstract System.DateTime Value { get; ---set;--- }
```

Added properties:

```csharp
public virtual bool IsFloating { get; }
public virtual System.TimeOnly? Time { get; }
```

Removed methods:

```csharp
public virtual IDateTime Add (System.TimeSpan ts);
public virtual IDateTime AddMilliseconds (int milliseconds);
public virtual IDateTime AddTicks (long ticks);
public virtual System.TimeSpan Subtract (IDateTime dt);
public virtual IDateTime Subtract (System.TimeSpan ts);
```

Modified methods:

```diff
-public abstract IDateTime ToTimeZone (string tzId)
+public abstract IDateTime ToTimeZone (string otherTzId)
```

Added methods:

```csharp
public virtual IDateTime Add (Duration d);
public virtual Duration Subtract (IDateTime dt);
public virtual System.TimeSpan SubtractExact (IDateTime dt);
```


#### Type Changed: Ical.Net.DataTypes.Organizer

Modified methods:

```diff
-public override virtual void CopyFrom (Ical.Net.ICopyable obj)
+public override final void CopyFrom (Ical.Net.ICopyable obj)
```


#### Type Changed: Ical.Net.DataTypes.Period

Removed constructors:

```csharp
public Period ();
public Period (IDateTime occurs);
public Period (IDateTime start, System.TimeSpan duration);
```

Modified constructors:

```diff
-public Period (IDateTime start, IDateTime end = NULL)
+public Period (IDateTime start, IDateTime end)
```

Added constructor:

```csharp
public Period (IDateTime start, Duration duration);
```

Modified properties:

```diff
-public virtual System.TimeSpan Duration { get; ---set;--- }
+public virtual Duration? Duration { get; set; }
 public virtual IDateTime EndTime { get; ---set;--- }
 public virtual IDateTime StartTime { get; ---set;--- }
```

Added properties:

```csharp
public virtual Duration? EffectiveDuration { get; }
public virtual IDateTime EffectiveEndTime { get; }
```


#### Type Changed: Ical.Net.DataTypes.RecurrencePattern

Removed properties:

```csharp
public Ical.Net.RecurrenceEvaluationModeType EvaluationMode { get; set; }
public Ical.Net.RecurrenceRestrictionType RestrictionType { get; set; }
```

Modified properties:

```diff
-public int Count { get; set; }
+public int? Count { get; set; }
-public System.DateTime Until { get; set; }
+public System.DateTime? Until { get; set; }
```


#### Type Changed: Ical.Net.DataTypes.Trigger

Removed constructor:

```csharp
public Trigger (System.TimeSpan ts);
```

Added constructor:

```csharp
public Trigger (Duration ts);
```

Modified properties:

```diff
-public virtual System.TimeSpan? Duration { get; set; }
+public virtual Duration? Duration { get; set; }
```


#### Type Changed: Ical.Net.DataTypes.UtcOffset

Added method:

```csharp
public override void CopyFrom (Ical.Net.ICopyable obj);
```


#### Type Changed: Ical.Net.DataTypes.WeekDay

Modified properties:

```diff
-public virtual int Offset { get; set; }
+public virtual int? Offset { get; set; }
```


#### Removed Type Ical.Net.DataTypes.PeriodList
#### New Type: Ical.Net.DataTypes.Duration

```csharp
public struct Duration {
	// constructors
	public Duration (int? weeks, int? days, int? hours, int? minutes, int? seconds);
	// properties
	public int? Days { get; }
	public bool HasDate { get; }
	public bool HasTime { get; }
	public int? Hours { get; }
	public int? Minutes { get; }
	public int? Seconds { get; }
	public int Sign { get; }
	public int? Weeks { get; }
	public static Duration Zero { get; }
	// methods
	public static Duration FromDays (int days);
	public static Duration FromHours (int hours);
	public static Duration FromMinutes (int minutes);
	public static Duration FromSeconds (int seconds);
	public static Duration FromWeeks (int weeks);
	public static Duration Parse (string value);
	public override string ToString ();
	public static Duration op_UnaryNegation (Duration d);
}
```

#### New Type: Ical.Net.DataTypes.ExceptionDates

```csharp
public class ExceptionDates : Ical.Net.DataTypes.PeriodListWrapperBase {
	// methods
	public ExceptionDates Add (IDateTime dt);
	public ExceptionDates AddRange (System.Collections.Generic.IEnumerable<IDateTime> dates);
}
```

#### New Type: Ical.Net.DataTypes.PeriodListWrapperBase

```csharp
public abstract class PeriodListWrapperBase {
	// methods
	public void Clear ();
	public bool Contains (IDateTime dt);
	public System.Collections.Generic.IEnumerable<IDateTime> GetAllDates ();
	public bool Remove (IDateTime dt);
}
```

#### New Type: Ical.Net.DataTypes.RecurrenceDates

```csharp
public class RecurrenceDates : Ical.Net.DataTypes.PeriodListWrapperBase {
	// methods
	public RecurrenceDates Add (IDateTime dt);
	public RecurrenceDates Add (Period period);
	public RecurrenceDates AddRange (System.Collections.Generic.IEnumerable<IDateTime> dates);
	public RecurrenceDates AddRange (System.Collections.Generic.IEnumerable<Period> periods);
	public bool Contains (Period period);
	public System.Collections.Generic.IEnumerable<Period> GetAllPeriods ();
	public bool Remove (Period period);
}
```


### Namespace Ical.Net.Evaluation

#### Type Changed: Ical.Net.Evaluation.Evaluator

Removed constructors:

```csharp
protected Evaluator (Ical.Net.DataTypes.ICalendarDataType dataType);
protected Evaluator (Ical.Net.ICalendarObject associatedObject);
```

Removed field:

```csharp
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> MPeriods;
```

Removed properties:

```csharp
protected virtual Ical.Net.ICalendarObject AssociatedObject { get; set; }
public virtual System.DateTime EvaluationEndBounds { get; set; }
public virtual System.DateTime EvaluationStartBounds { get; set; }
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Periods { get; }
```

Removed methods:

```csharp
public virtual void Clear ();
protected Ical.Net.DataTypes.IDateTime ConvertToIDateTime (System.DateTime dt, Ical.Net.DataTypes.IDateTime referenceDate);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added method:

```csharp
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.EventEvaluator

Modified properties:

```diff
 protected Ical.Net.CalendarComponents.CalendarEvent CalendarEvent { get; ---set;--- }
```

Removed method:

```csharp
public override System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceTime, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added method:

```csharp
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceTime, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.IEvaluator

Removed properties:

```csharp
public virtual Ical.Net.ICalendarObject AssociatedObject { get; }
public virtual System.DateTime EvaluationEndBounds { get; }
public virtual System.DateTime EvaluationStartBounds { get; }
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Periods { get; }
```

Removed methods:

```csharp
public virtual void Clear ();
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added method:

```csharp
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.RecurrencePatternEvaluator

Removed method:

```csharp
public override System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added method:

```csharp
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.RecurringEvaluator

Removed methods:

```csharp
public override System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateExDate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd);
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateExRule (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd);
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateRDate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd);
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateRRule (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added methods:

```csharp
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateExDate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateExRule (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateRDate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateRRule (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.TimeZoneInfoEvaluator

Removed method:

```csharp
public override System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added method:

```csharp
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.TodoEvaluator

Removed methods:

```csharp
public void DetermineStartingRecurrence (Ical.Net.DataTypes.PeriodList rdate, ref Ical.Net.DataTypes.IDateTime referenceDateTime);
public void DetermineStartingRecurrence (Ical.Net.DataTypes.RecurrencePattern recur, ref Ical.Net.DataTypes.IDateTime referenceDateTime);
public override System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
public void EvaluateToPreviousOccurrence (Ical.Net.DataTypes.IDateTime completedDate, Ical.Net.DataTypes.IDateTime currDt);
```

Added method:

```csharp
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, Ical.Net.DataTypes.IDateTime periodStart, Ical.Net.DataTypes.IDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Removed Type Ical.Net.Evaluation.PeriodListEvaluator
#### Removed Type Ical.Net.Evaluation.TimeZoneEvaluator

### Namespace Ical.Net.Serialization.DataTypes

#### Type Changed: Ical.Net.Serialization.DataTypes.RecurrencePatternSerializer

Removed method:

```csharp
public virtual void CheckMutuallyExclusive<T, TU> (string name1, string name2, T obj1, TU obj2);
```

Added methods:

```csharp
public virtual void CheckMutuallyExclusive<T, TU> (string name1, string name2, T? obj1, TU? obj2);
public virtual void CheckRange (string name, int? value, int min, int max);
public virtual void CheckRange (string name, int? value, int min, int max, bool allowZero);
```


#### Removed Type Ical.Net.Serialization.DataTypes.TimeSpanSerializer
#### New Type: Ical.Net.Serialization.DataTypes.DurationSerializer

```csharp
public class DurationSerializer : Ical.Net.Serialization.SerializerBase, Ical.Net.IServiceProvider, Ical.Net.Serialization.ISerializer, Ical.Net.Serialization.IStringSerializer {
	// constructors
	public DurationSerializer ();
	public DurationSerializer (Ical.Net.Serialization.SerializationContext ctx);
	// properties
	public override System.Type TargetType { get; }
	// methods
	public override object Deserialize (System.IO.TextReader tr);
	public override string SerializeToString (object obj);
}
```
