# API diff: Ical.Net.dll

## Ical.Net.dll - Breaking Changes Only

> Assembly Version Changed: 5.0.0-pre.40 vs 4.3.1

### Namespace Ical.Net

#### Type Changed: Ical.Net.Calendar

Removed properties:

```csharp
public RecurrenceEvaluationModeType RecurrenceEvaluationMode { get; set; }
public RecurrenceRestrictionType RecurrenceRestriction { get; set; }
```

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public void Dispose ();

[Obsolete ("This method is no longer supported.  Use GetOccurrences() instead.")]
public void Evaluate<T> (DataTypes.IDateTime, DataTypes.IDateTime);

[Obsolete ("This method is no longer supported.  Use GetOccurrences() instead.")]
public void Evaluate (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee>, DataTypes.IDateTime, DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime, System.DateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime, System.DateTime);
```


#### Type Changed: Ical.Net.CalendarCollection

Removed methods:

```csharp
public void ClearEvaluation ();
public CalendarComponents.FreeBusy GetFreeBusy (DataTypes.IDateTime, DataTypes.IDateTime);
public CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee>, DataTypes.IDateTime, DataTypes.IDateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime, DataTypes.IDateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime, DataTypes.IDateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime, System.DateTime);
public System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime, System.DateTime);
```


#### Type Changed: Ical.Net.CalendarExtensions

Removed method:

```csharp
public static int GetIso8601WeekOfYear (this System.Globalization.Calendar, System.DateTime, System.Globalization.CalendarWeekRule, System.DayOfWeek);
```


#### Type Changed: Ical.Net.CalendarObjectBase

Modified constructors:

```diff
-public CalendarObjectBase ()
+protected CalendarObjectBase ()
```


#### Type Changed: Ical.Net.CalendarObjectList

Removed constructor:

```csharp
public CalendarObjectList (ICalendarObject);
```


#### Type Changed: Ical.Net.FrequencyOccurrence

Removed value:

```csharp
None = -2147483648,
```


#### Type Changed: Ical.Net.IGetFreeBusy

Removed methods:

```csharp
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee>, DataTypes.IDateTime, DataTypes.IDateTime);
```


#### Type Changed: Ical.Net.IGetOccurrences

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime, System.DateTime);
```


#### Type Changed: Ical.Net.IGetOccurrencesTyped

Removed methods:

```csharp
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime, System.DateTime);
```


#### Type Changed: Ical.Net.VTimeZoneInfo

Modified properties:

```diff
-public virtual DataTypes.IDateTime DtStart { get; set; }
+public virtual DataTypes.CalDateTime DtStart { get; set; }
-public virtual System.Collections.Generic.IList<DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public virtual DataTypes.ExceptionDates ExceptionDates { get; set; }
-public virtual System.Collections.Generic.IList<DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public virtual DataTypes.RecurrenceDates RecurrenceDates { get; set; }
-public virtual DataTypes.IDateTime RecurrenceId { get; set; }
+public virtual DataTypes.CalDateTime RecurrenceId { get; set; }
-public virtual DataTypes.IDateTime Start { get; set; }
+public virtual DataTypes.CalDateTime Start { get; set; }
```

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (DataTypes.IDateTime, DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<DataTypes.Occurrence> GetOccurrences (System.DateTime, System.DateTime);
```


#### Removed Type Ical.Net.RecurrenceEvaluationModeType
#### Removed Type Ical.Net.RecurrenceRestrictionType

### Namespace Ical.Net.CalendarComponents

#### Type Changed: Ical.Net.CalendarComponents.Alarm

Removed property:

```csharp
protected System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> Occurrences { get; set; }
```

Modified properties:

```diff
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration Duration { get; set; }
```

Removed methods:

```csharp
protected virtual void AddRepeatedItems ();
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> GetOccurrences (IRecurringComponent, Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.IDateTime);
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> Poll (Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.IDateTime);
```


#### Type Changed: Ical.Net.CalendarComponents.CalendarEvent

Removed property:

```csharp
public Ical.Net.DataTypes.IDateTime DtStart { get; set; }
```

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime DtEnd { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtEnd { get; set; }
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration? Duration { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime End { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime End { get; set; }
 public virtual bool IsAllDay { get; ---set;--- }
```

Removed methods:

```csharp
public virtual bool OccursAt (Ical.Net.DataTypes.IDateTime);
public virtual bool OccursOn (Ical.Net.DataTypes.IDateTime);
```


#### Type Changed: Ical.Net.CalendarComponents.FreeBusy

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime DtEnd { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtEnd { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime DtStart { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtStart { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime End { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime End { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime Start { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Start { get; set; }
```

Removed methods:

```csharp
public static FreeBusy CreateRequest (Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.Organizer, System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Attendee>);
public virtual Ical.Net.FreeBusyStatus GetFreeBusyStatus (Ical.Net.DataTypes.IDateTime);
```


#### Type Changed: Ical.Net.CalendarComponents.IAlarmContainer

Removed method:

```csharp
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> PollAlarms (Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.IDateTime);
```


#### Type Changed: Ical.Net.CalendarComponents.IRecurrable

Modified properties:

```diff
-public abstract System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public abstract Ical.Net.DataTypes.ExceptionDates ExceptionDates { get; set; }
-public abstract System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public abstract Ical.Net.DataTypes.RecurrenceDates RecurrenceDates { get; set; }
-public abstract Ical.Net.DataTypes.IDateTime RecurrenceId { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime RecurrenceId { get; set; }
-public abstract Ical.Net.DataTypes.IDateTime Start { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime Start { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.IRecurringComponent

Modified properties:

```diff
-public abstract Ical.Net.DataTypes.IDateTime Created { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime Created { get; set; }
-public abstract Ical.Net.DataTypes.IDateTime LastModified { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime LastModified { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.IUniqueComponent

Modified properties:

```diff
-public abstract Ical.Net.DataTypes.IDateTime DtStamp { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime DtStamp { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.RecurringComponent

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime Created { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Created { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime DtStart { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtStart { get; set; }
-public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public virtual Ical.Net.DataTypes.ExceptionDates ExceptionDates { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime LastModified { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime LastModified { get; set; }
-public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public virtual Ical.Net.DataTypes.RecurrenceDates RecurrenceDates { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime RecurrenceId { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime RecurrenceId { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime Start { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Start { get; set; }
```

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime, System.DateTime);
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> PollAlarms (Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.IDateTime);
```


#### Type Changed: Ical.Net.CalendarComponents.Todo

Removed property:

```csharp
public Ical.Net.DataTypes.IDateTime DtStart { get; set; }
```

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime Completed { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Completed { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime Due { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Due { get; set; }
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration? Duration { get; set; }
```

Removed methods:

```csharp
public virtual bool IsActive (Ical.Net.DataTypes.IDateTime);
public virtual bool IsCompleted (Ical.Net.DataTypes.IDateTime);
```


#### Type Changed: Ical.Net.CalendarComponents.UniqueComponent

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime DtStamp { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtStamp { get; set; }
```



### Namespace Ical.Net.DataTypes

#### Type Changed: Ical.Net.DataTypes.AlarmOccurrence

Removed constructor:

```csharp
public AlarmOccurrence (Ical.Net.CalendarComponents.Alarm, IDateTime, Ical.Net.CalendarComponents.IRecurringComponent);
```

Modified properties:

```diff
-public IDateTime DateTime { get; set; }
+public CalDateTime DateTime { get; set; }
```


#### Type Changed: Ical.Net.DataTypes.CalDateTime

Modified base type:

```diff
-Ical.Net.DataTypes.EncodableDataType
+System.Object
```

Removed constructors:

```csharp
public CalDateTime ();
public CalDateTime (IDateTime);
public CalDateTime (System.DateTime);
public CalDateTime (string);
public CalDateTime (System.DateTime, string);
public CalDateTime (int, int, int, string);
public CalDateTime (int, int, int, int, int, int);
public CalDateTime (int, int, int, int, int, int, string, Ical.Net.Calendar);
```

Removed interfaces:

```csharp
ICalendarDataType
ICalendarParameterCollectionContainer
IDateTime
IEncodableDataType
Ical.Net.ICopyable
Ical.Net.IServiceProvider
System.IComparable<IDateTime>
```

Removed properties:

```csharp
public System.DateTimeOffset AsDateTimeOffset { get; }
public System.DateTime AsSystemLocal { get; }
public Ical.Net.ICalendarObject AssociatedObject { get; set; }
public bool HasDate { get; set; }
public int Millisecond { get; }
public long Ticks { get; }
public System.TimeSpan TimeOfDay { get; }
```

Modified properties:

```diff
-public System.DateTime Date { get; }
+public System.DateOnly Date { get; }
 public bool HasTime { get; ---set;--- }
 public string TzId { get; ---set;--- }
 public System.DateTime Value { get; ---set;--- }
```

Removed methods:

```csharp
public virtual IDateTime Add (System.TimeSpan);
public virtual IDateTime AddDays (int);
public virtual IDateTime AddHours (int);
public virtual IDateTime AddMilliseconds (int);
public virtual IDateTime AddMinutes (int);
public virtual IDateTime AddMonths (int);
public virtual IDateTime AddSeconds (int);
public virtual IDateTime AddTicks (long);
public virtual IDateTime AddYears (int);
public virtual void AssociateWith (IDateTime);
public virtual int CompareTo (IDateTime);
public virtual bool GreaterThan (IDateTime);
public virtual bool GreaterThanOrEqual (IDateTime);
public virtual bool LessThan (IDateTime);
public virtual bool LessThanOrEqual (IDateTime);
public virtual System.TimeSpan Subtract (IDateTime);
public virtual IDateTime Subtract (System.TimeSpan);
public virtual IDateTime ToTimeZone (string);
public static IDateTime op_Addition (CalDateTime, System.TimeSpan);
public static bool op_Equality (CalDateTime, IDateTime);
public static bool op_GreaterThan (CalDateTime, IDateTime);
public static bool op_GreaterThanOrEqual (CalDateTime, IDateTime);
public static bool op_Inequality (CalDateTime, IDateTime);
public static bool op_LessThan (CalDateTime, IDateTime);
public static bool op_LessThanOrEqual (CalDateTime, IDateTime);
public static System.TimeSpan op_Subtraction (CalDateTime, IDateTime);
public static IDateTime op_Subtraction (CalDateTime, System.TimeSpan);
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
public Period (IDateTime);
public Period (IDateTime, IDateTime);
public Period (IDateTime, System.TimeSpan);
```

Modified properties:

```diff
-public virtual System.TimeSpan Duration { get; ---set;--- }
+public virtual Duration? Duration { get; set; }
-public virtual IDateTime EndTime { get; ---set;--- }
+public virtual CalDateTime EndTime { get; set; }
-public virtual IDateTime StartTime { get; ---set;--- }
+public virtual CalDateTime StartTime { get; set; }
```

Removed method:

```csharp
public virtual bool Contains (IDateTime);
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
+public CalDateTime Until { get; set; }
```


#### Type Changed: Ical.Net.DataTypes.Trigger

Removed constructor:

```csharp
public Trigger (System.TimeSpan);
```

Modified properties:

```diff
-public virtual IDateTime DateTime { get; set; }
+public virtual CalDateTime DateTime { get; set; }
-public virtual System.TimeSpan? Duration { get; set; }
+public virtual Duration? Duration { get; set; }
```


#### Type Changed: Ical.Net.DataTypes.WeekDay

Modified properties:

```diff
-public virtual int Offset { get; set; }
+public virtual int? Offset { get; set; }
```


#### Removed Type Ical.Net.DataTypes.IDateTime
#### Removed Type Ical.Net.DataTypes.PeriodList

### Namespace Ical.Net.Evaluation

#### Type Changed: Ical.Net.Evaluation.Evaluator

Removed constructors:

```csharp
protected Evaluator (Ical.Net.DataTypes.ICalendarDataType);
protected Evaluator (Ical.Net.ICalendarObject);
```

Removed field:

```csharp
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> MPeriods;
```

Removed properties:

```csharp
protected Ical.Net.ICalendarObject AssociatedObject { get; set; }
public System.DateTime EvaluationEndBounds { get; set; }
public System.DateTime EvaluationStartBounds { get; set; }
public System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Periods { get; }
```

Removed methods:

```csharp
public virtual void Clear ();
protected Ical.Net.DataTypes.IDateTime ConvertToIDateTime (System.DateTime, Ical.Net.DataTypes.IDateTime);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime, System.DateTime, System.DateTime, bool);
```


#### Type Changed: Ical.Net.Evaluation.EventEvaluator

Modified properties:

```diff
 protected Ical.Net.CalendarComponents.CalendarEvent CalendarEvent { get; ---set;--- }
```


#### Type Changed: Ical.Net.Evaluation.IEvaluator

Removed properties:

```csharp
public Ical.Net.ICalendarObject AssociatedObject { get; }
public System.DateTime EvaluationEndBounds { get; }
public System.DateTime EvaluationStartBounds { get; }
public System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Periods { get; }
```

Removed methods:

```csharp
public virtual void Clear ();
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime, System.DateTime, System.DateTime, bool);
```


#### Type Changed: Ical.Net.Evaluation.RecurringEvaluator

Removed methods:

```csharp
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateExDate (Ical.Net.DataTypes.IDateTime, System.DateTime, System.DateTime);
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateExRule (Ical.Net.DataTypes.IDateTime, System.DateTime, System.DateTime);
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateRDate (Ical.Net.DataTypes.IDateTime, System.DateTime, System.DateTime);
protected System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> EvaluateRRule (Ical.Net.DataTypes.IDateTime, System.DateTime, System.DateTime, bool);
```


#### Type Changed: Ical.Net.Evaluation.TodoEvaluator

Removed methods:

```csharp
public void DetermineStartingRecurrence (Ical.Net.DataTypes.PeriodList, ref Ical.Net.DataTypes.IDateTime);
public void DetermineStartingRecurrence (Ical.Net.DataTypes.RecurrencePattern, ref Ical.Net.DataTypes.IDateTime);
public void EvaluateToPreviousOccurrence (Ical.Net.DataTypes.IDateTime, Ical.Net.DataTypes.IDateTime);
```


#### Removed Type Ical.Net.Evaluation.PeriodListEvaluator
#### Removed Type Ical.Net.Evaluation.TimeZoneEvaluator

### Namespace Ical.Net.Serialization.DataTypes

#### Type Changed: Ical.Net.Serialization.DataTypes.DateTimeSerializer

Modified base type:

```diff
-Ical.Net.Serialization.DataTypes.EncodableDataTypeSerializer
+Ical.Net.Serialization.SerializerBase
```


#### Type Changed: Ical.Net.Serialization.DataTypes.RecurrencePatternSerializer

Removed method:

```csharp
public virtual void CheckMutuallyExclusive<T, TU> (string, string, T, TU);
```


#### Removed Type Ical.Net.Serialization.DataTypes.TimeSpanSerializer

# API diff: Ical.Net.dll

## Ical.Net.dll - All Changes

> Assembly Version Changed: 5.0.0-pre.40 vs 4.3.1.0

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
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.IDateTime fromInclusive, DataTypes.IDateTime toExclusive);
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee> contacts, DataTypes.IDateTime fromInclusive, DataTypes.IDateTime toExclusive);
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
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.CalDateTime fromInclusive, DataTypes.CalDateTime toExclusive);
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee> contacts, DataTypes.CalDateTime fromInclusive, DataTypes.CalDateTime toExclusive);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.CalDateTime startTime, DataTypes.CalDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.CalDateTime startTime, DataTypes.CalDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime? startTime, System.DateTime? endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (System.DateTime? startTime, System.DateTime? endTime);
```


#### Type Changed: Ical.Net.CalendarCollection

Removed methods:

```csharp
public void ClearEvaluation ();
public CalendarComponents.FreeBusy GetFreeBusy (DataTypes.IDateTime fromInclusive, DataTypes.IDateTime toExclusive);
public CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee> contacts, DataTypes.IDateTime fromInclusive, DataTypes.IDateTime toExclusive);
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
public CalendarComponents.FreeBusy GetFreeBusy (DataTypes.CalDateTime fromInclusive, DataTypes.CalDateTime toExclusive);
public CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee> contacts, DataTypes.CalDateTime fromInclusive, DataTypes.CalDateTime toExclusive);
public System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.CalDateTime startTime, DataTypes.CalDateTime endTime);
public System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.CalDateTime startTime, DataTypes.CalDateTime endTime);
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


#### Type Changed: Ical.Net.IGetFreeBusy

Removed methods:

```csharp
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.IDateTime fromInclusive, DataTypes.IDateTime toExclusive);
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee> contacts, DataTypes.IDateTime fromInclusive, DataTypes.IDateTime toExclusive);
```

Added methods:

```csharp
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.CalDateTime fromInclusive, DataTypes.CalDateTime toExclusive);
public virtual CalendarComponents.FreeBusy GetFreeBusy (DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<DataTypes.Attendee> contacts, DataTypes.CalDateTime fromInclusive, DataTypes.CalDateTime toExclusive);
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
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.CalDateTime startTime, DataTypes.CalDateTime endTime);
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
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (DataTypes.CalDateTime startTime, DataTypes.CalDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences<T> (System.DateTime? startTime, System.DateTime? endTime);
```


#### Type Changed: Ical.Net.VTimeZoneInfo

Modified properties:

```diff
-public virtual DataTypes.IDateTime DtStart { get; set; }
+public virtual DataTypes.CalDateTime DtStart { get; set; }
-public virtual System.Collections.Generic.IList<DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public virtual DataTypes.ExceptionDates ExceptionDates { get; set; }
-public virtual System.Collections.Generic.IList<DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public virtual DataTypes.RecurrenceDates RecurrenceDates { get; set; }
-public virtual DataTypes.IDateTime RecurrenceId { get; set; }
+public virtual DataTypes.CalDateTime RecurrenceId { get; set; }
-public virtual DataTypes.IDateTime Start { get; set; }
+public virtual DataTypes.CalDateTime Start { get; set; }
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
public virtual System.Collections.Generic.IEnumerable<DataTypes.Occurrence> GetOccurrences (DataTypes.CalDateTime startTime, DataTypes.CalDateTime endTime);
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

Removed methods:

```csharp
protected virtual void AddRepeatedItems ();
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> GetOccurrences (IRecurringComponent rc, Ical.Net.DataTypes.IDateTime fromDate, Ical.Net.DataTypes.IDateTime toDate);
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> Poll (Ical.Net.DataTypes.IDateTime start, Ical.Net.DataTypes.IDateTime end);
```

Added methods:

```csharp
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> GetOccurrences (IRecurringComponent rc, Ical.Net.DataTypes.CalDateTime fromDate, Ical.Net.DataTypes.CalDateTime toDate);
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> Poll (Ical.Net.DataTypes.CalDateTime start, Ical.Net.DataTypes.CalDateTime end);
```


#### Type Changed: Ical.Net.CalendarComponents.CalendarEvent

Removed property:

```csharp
public override Ical.Net.DataTypes.IDateTime DtStart { get; set; }
```

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime DtEnd { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtEnd { get; set; }
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration? Duration { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime End { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime End { get; set; }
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


#### Type Changed: Ical.Net.CalendarComponents.FreeBusy

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime DtEnd { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtEnd { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime DtStart { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtStart { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime End { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime End { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime Start { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Start { get; set; }
```

Removed methods:

```csharp
public static FreeBusy CreateRequest (Ical.Net.DataTypes.IDateTime fromInclusive, Ical.Net.DataTypes.IDateTime toExclusive, Ical.Net.DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Attendee> contacts);
public virtual Ical.Net.FreeBusyStatus GetFreeBusyStatus (Ical.Net.DataTypes.IDateTime dt);
```

Added methods:

```csharp
public static FreeBusy CreateRequest (Ical.Net.DataTypes.CalDateTime fromInclusive, Ical.Net.DataTypes.CalDateTime toExclusive, Ical.Net.DataTypes.Organizer organizer, System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Attendee> contacts);
public virtual Ical.Net.FreeBusyStatus GetFreeBusyStatus (Ical.Net.DataTypes.CalDateTime dt);
```


#### Type Changed: Ical.Net.CalendarComponents.IAlarmContainer

Removed method:

```csharp
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> PollAlarms (Ical.Net.DataTypes.IDateTime startTime, Ical.Net.DataTypes.IDateTime endTime);
```

Added method:

```csharp
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> PollAlarms (Ical.Net.DataTypes.CalDateTime startTime, Ical.Net.DataTypes.CalDateTime endTime);
```


#### Type Changed: Ical.Net.CalendarComponents.IRecurrable

Modified properties:

```diff
-public abstract System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public abstract Ical.Net.DataTypes.ExceptionDates ExceptionDates { get; set; }
-public abstract System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public abstract Ical.Net.DataTypes.RecurrenceDates RecurrenceDates { get; set; }
-public abstract Ical.Net.DataTypes.IDateTime RecurrenceId { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime RecurrenceId { get; set; }
-public abstract Ical.Net.DataTypes.IDateTime Start { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime Start { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.IRecurringComponent

Modified properties:

```diff
-public abstract Ical.Net.DataTypes.IDateTime Created { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime Created { get; set; }
-public abstract Ical.Net.DataTypes.IDateTime LastModified { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime LastModified { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.IUniqueComponent

Modified properties:

```diff
-public abstract Ical.Net.DataTypes.IDateTime DtStamp { get; set; }
+public abstract Ical.Net.DataTypes.CalDateTime DtStamp { get; set; }
```


#### Type Changed: Ical.Net.CalendarComponents.RecurringComponent

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime Created { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Created { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime DtStart { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtStart { get; set; }
-public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> ExceptionDates { get; ---set;--- }
+public virtual Ical.Net.DataTypes.ExceptionDates ExceptionDates { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime LastModified { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime LastModified { get; set; }
-public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.PeriodList> RecurrenceDates { get; ---set;--- }
+public virtual Ical.Net.DataTypes.RecurrenceDates RecurrenceDates { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime RecurrenceId { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime RecurrenceId { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime Start { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Start { get; set; }
```

Removed methods:

```csharp
public virtual void ClearEvaluation ();
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.IDateTime dt);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime dt);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.IDateTime startTime, Ical.Net.DataTypes.IDateTime endTime);
public virtual System.Collections.Generic.HashSet<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime startTime, System.DateTime endTime);
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> PollAlarms (Ical.Net.DataTypes.IDateTime startTime, Ical.Net.DataTypes.IDateTime endTime);
```

Added methods:

```csharp
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Occurrence> GetOccurrences (Ical.Net.DataTypes.CalDateTime startTime, Ical.Net.DataTypes.CalDateTime endTime);
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Occurrence> GetOccurrences (System.DateTime? startTime, System.DateTime? endTime);
public virtual System.Collections.Generic.IList<Ical.Net.DataTypes.AlarmOccurrence> PollAlarms (Ical.Net.DataTypes.CalDateTime startTime, Ical.Net.DataTypes.CalDateTime endTime);
```


#### Type Changed: Ical.Net.CalendarComponents.Todo

Removed property:

```csharp
public override Ical.Net.DataTypes.IDateTime DtStart { get; set; }
```

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime Completed { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Completed { get; set; }
-public virtual Ical.Net.DataTypes.IDateTime Due { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime Due { get; set; }
-public virtual System.TimeSpan Duration { get; set; }
+public virtual Ical.Net.DataTypes.Duration? Duration { get; set; }
```

Removed methods:

```csharp
public virtual bool IsActive (Ical.Net.DataTypes.IDateTime currDt);
public virtual bool IsCompleted (Ical.Net.DataTypes.IDateTime currDt);
```

Added methods:

```csharp
public virtual bool IsActive (Ical.Net.DataTypes.CalDateTime currDt);
public virtual bool IsCompleted (Ical.Net.DataTypes.CalDateTime currDt);
```


#### Type Changed: Ical.Net.CalendarComponents.UniqueComponent

Modified properties:

```diff
-public virtual Ical.Net.DataTypes.IDateTime DtStamp { get; set; }
+public virtual Ical.Net.DataTypes.CalDateTime DtStamp { get; set; }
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

#### Type Changed: Ical.Net.DataTypes.AlarmOccurrence

Removed constructor:

```csharp
public AlarmOccurrence (Ical.Net.CalendarComponents.Alarm a, IDateTime dt, Ical.Net.CalendarComponents.IRecurringComponent rc);
```

Added constructor:

```csharp
public AlarmOccurrence (Ical.Net.CalendarComponents.Alarm a, CalDateTime dt, Ical.Net.CalendarComponents.IRecurringComponent rc);
```

Modified properties:

```diff
-public IDateTime DateTime { get; set; }
+public CalDateTime DateTime { get; set; }
```


#### Type Changed: Ical.Net.DataTypes.CalDateTime

Modified base type:

```diff
-Ical.Net.DataTypes.EncodableDataType
+System.Object
```

Removed constructors:

```csharp
public CalDateTime ();
public CalDateTime (IDateTime value);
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
public CalDateTime (CalDateTime value);
public CalDateTime (System.DateOnly date);
public CalDateTime (System.DateTime value, bool hasTime);
public CalDateTime (string value, string tzId);
public CalDateTime (System.DateOnly date, System.TimeOnly? time, string tzId);
public CalDateTime (System.DateTime value, string tzId, bool hasTime);
```

Removed interfaces:

```csharp
ICalendarDataType
ICalendarParameterCollectionContainer
IDateTime
IEncodableDataType
Ical.Net.ICopyable
Ical.Net.IServiceProvider
System.IComparable<IDateTime>
```

Added interface:

```csharp
System.IComparable<CalDateTime>
```

Added field:

```csharp
public static const string UtcTzId = "UTC";
```

Removed properties:

```csharp
public virtual System.DateTimeOffset AsDateTimeOffset { get; }
public virtual System.DateTime AsSystemLocal { get; }
public override Ical.Net.ICalendarObject AssociatedObject { get; set; }
public virtual bool HasDate { get; set; }
public virtual int Millisecond { get; }
public virtual long Ticks { get; }
public System.TimeSpan TimeOfDay { get; }
```

Modified properties:

```diff
-public virtual System.DateTime AsUtc { get; }
+public final System.DateTime AsUtc { get; }
-public virtual System.DateTime---System.DateOnly--- Date { get; }
+public final +++System.DateTime+++System.DateOnly Date { get; }
-public virtual int Day { get; }
+public final int Day { get; }
-public virtual System.DayOfWeek DayOfWeek { get; }
+public final System.DayOfWeek DayOfWeek { get; }
-public virtual bool HasTime { get; ---set;--- }
+public final bool HasTime { get; set; }
-public virtual int Hour { get; }
+public final int Hour { get; }
-public virtual bool IsUtc { get; }
+public final bool IsUtc { get; }
-public virtual int Minute { get; }
+public final int Minute { get; }
-public virtual int Month { get; }
+public final int Month { get; }
-public virtual int Second { get; }
+public final int Second { get; }
-public virtual string TimeZoneName { get; }
+public final string TimeZoneName { get; }
-public virtual string TzId { get; ---set;--- }
+public final string TzId { get; set; }
-public virtual System.DateTime Value { get; ---set;--- }
+public final System.DateTime Value { get; set; }
-public virtual int Year { get; }
+public final int Year { get; }
```

Added properties:

```csharp
public bool IsFloating { get; }
public System.TimeOnly? Time { get; }
public static CalDateTime UtcNow { get; }
```

Removed methods:

```csharp
public virtual IDateTime Add (System.TimeSpan ts);
public virtual IDateTime AddDays (int days);
public virtual IDateTime AddHours (int hours);
public virtual IDateTime AddMilliseconds (int milliseconds);
public virtual IDateTime AddMinutes (int minutes);
public virtual IDateTime AddMonths (int months);
public virtual IDateTime AddSeconds (int seconds);
public virtual IDateTime AddTicks (long ticks);
public virtual IDateTime AddYears (int years);
public virtual void AssociateWith (IDateTime dt);
public virtual int CompareTo (IDateTime dt);
public override void CopyFrom (Ical.Net.ICopyable obj);
public virtual bool GreaterThan (IDateTime dt);
public virtual bool GreaterThanOrEqual (IDateTime dt);
public virtual bool LessThan (IDateTime dt);
public virtual bool LessThanOrEqual (IDateTime dt);
public virtual System.TimeSpan Subtract (IDateTime dt);
public virtual IDateTime Subtract (System.TimeSpan ts);
public virtual IDateTime ToTimeZone (string tzId);
public static IDateTime op_Addition (CalDateTime left, System.TimeSpan right);
public static bool op_Equality (CalDateTime left, IDateTime right);
public static bool op_GreaterThan (CalDateTime left, IDateTime right);
public static bool op_GreaterThanOrEqual (CalDateTime left, IDateTime right);
public static bool op_Inequality (CalDateTime left, IDateTime right);
public static bool op_LessThan (CalDateTime left, IDateTime right);
public static bool op_LessThanOrEqual (CalDateTime left, IDateTime right);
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
public CalDateTime Add (Duration d);
public CalDateTime AddDays (int days);
public CalDateTime AddHours (int hours);
public CalDateTime AddMinutes (int minutes);
public CalDateTime AddMonths (int months);
public CalDateTime AddSeconds (int seconds);
public CalDateTime AddYears (int years);
public virtual int CompareTo (CalDateTime dt);
public bool GreaterThan (CalDateTime dt);
public bool GreaterThanOrEqual (CalDateTime dt);
public bool LessThan (CalDateTime dt);
public bool LessThanOrEqual (CalDateTime dt);
public Duration Subtract (CalDateTime dt);
public System.TimeSpan SubtractExact (CalDateTime dt);
public CalDateTime ToTimeZone (string otherTzId);
public static bool op_Equality (CalDateTime left, CalDateTime right);
public static bool op_GreaterThan (CalDateTime left, CalDateTime right);
public static bool op_GreaterThanOrEqual (CalDateTime left, CalDateTime right);
public static bool op_Inequality (CalDateTime left, CalDateTime right);
public static bool op_LessThan (CalDateTime left, CalDateTime right);
public static bool op_LessThanOrEqual (CalDateTime left, CalDateTime right);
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
public Period (IDateTime start, IDateTime end);
public Period (IDateTime start, System.TimeSpan duration);
```

Added constructors:

```csharp
public Period (CalDateTime start, CalDateTime end);
public Period (CalDateTime start, Duration duration);
```

Modified properties:

```diff
-public virtual System.TimeSpan Duration { get; ---set;--- }
+public virtual Duration? Duration { get; set; }
-public virtual IDateTime EndTime { get; ---set;--- }
+public virtual CalDateTime EndTime { get; set; }
-public virtual IDateTime StartTime { get; ---set;--- }
+public virtual CalDateTime StartTime { get; set; }
```

Added properties:

```csharp
public virtual Duration? EffectiveDuration { get; }
public virtual CalDateTime EffectiveEndTime { get; }
```

Removed method:

```csharp
public virtual bool Contains (IDateTime dt);
```

Added method:

```csharp
public virtual bool Contains (CalDateTime dt);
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
+public CalDateTime Until { get; set; }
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
-public virtual IDateTime DateTime { get; set; }
+public virtual CalDateTime DateTime { get; set; }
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


#### Removed Type Ical.Net.DataTypes.IDateTime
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
	public ExceptionDates Add (CalDateTime dt);
	public ExceptionDates AddRange (System.Collections.Generic.IEnumerable<CalDateTime> dates);
}
```

#### New Type: Ical.Net.DataTypes.PeriodListWrapperBase

```csharp
public abstract class PeriodListWrapperBase {
	// methods
	public void Clear ();
	public bool Contains (CalDateTime dt);
	public System.Collections.Generic.IEnumerable<CalDateTime> GetAllDates ();
	public bool Remove (CalDateTime dt);
}
```

#### New Type: Ical.Net.DataTypes.RecurrenceDates

```csharp
public class RecurrenceDates : Ical.Net.DataTypes.PeriodListWrapperBase {
	// methods
	public RecurrenceDates Add (CalDateTime dt);
	public RecurrenceDates Add (Period period);
	public RecurrenceDates AddRange (System.Collections.Generic.IEnumerable<CalDateTime> dates);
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
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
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
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.CalDateTime referenceTime, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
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
public virtual System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.RecurrencePatternEvaluator

Removed method:

```csharp
public override System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added method:

```csharp
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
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
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateExDate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateExRule (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateRDate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd);
protected System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> EvaluateRRule (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Type Changed: Ical.Net.Evaluation.TimeZoneInfoEvaluator

Removed method:

```csharp
public override System.Collections.Generic.HashSet<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.IDateTime referenceDate, System.DateTime periodStart, System.DateTime periodEnd, bool includeReferenceDateInResults);
```

Added method:

```csharp
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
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
public override System.Collections.Generic.IEnumerable<Ical.Net.DataTypes.Period> Evaluate (Ical.Net.DataTypes.CalDateTime referenceDate, Ical.Net.DataTypes.CalDateTime periodStart, Ical.Net.DataTypes.CalDateTime periodEnd, bool includeReferenceDateInResults);
```


#### Removed Type Ical.Net.Evaluation.PeriodListEvaluator
#### Removed Type Ical.Net.Evaluation.TimeZoneEvaluator

### Namespace Ical.Net.Serialization.DataTypes

#### Type Changed: Ical.Net.Serialization.DataTypes.DateTimeSerializer

Modified base type:

```diff
-Ical.Net.Serialization.DataTypes.EncodableDataTypeSerializer
+Ical.Net.Serialization.SerializerBase
```

Added method:

```csharp
public virtual System.Collections.Generic.IReadOnlyList<Ical.Net.CalendarParameter> GetParameters (object value);
```


#### Type Changed: Ical.Net.Serialization.DataTypes.RecurrencePatternSerializer

Removed method:

```csharp
public virtual void CheckMutuallyExclusive<T, TU> (string name1, string name2, T obj1, TU obj2);
```

Added methods:

```csharp
public virtual void CheckMutuallyExclusive (string name1, string name2, int? obj1, Ical.Net.DataTypes.CalDateTime obj2);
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

