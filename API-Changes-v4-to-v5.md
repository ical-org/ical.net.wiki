This file was generated with the **api-tool** of [ApiTools.NuGetDiff Repository](https://github.com/mattleibow/Mono.ApiTools.NuGetDiff)

# API diff: Ical.Net.dll - Breaking Changes Only

## Ical.Net.dll

> Assembly Version Changed: **5.0.0-daily.4 vs 4.3.1**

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
+public System.DateTime? Until { get; set; }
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
