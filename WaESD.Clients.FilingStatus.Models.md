## `FileStatusRecord`

Represents a filing status event.
```csharp
public class WaESD.Clients.FilingStatus.Models.FileStatusRecord

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `DateTime` | Date | Date event happened. | 
| `FilingStatusTypes` | Type | Status event of record. | 


## `FilingStatusReport`

Report detailing the current state of a filing.
```csharp
public class WaESD.Clients.FilingStatus.Models.FilingStatusReport

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ESDNum | ESD number associated with report. | 
| `IEnumerable<FileStatusRecord>` | History | Collection of records detailing the history of the filing. | 
| `IEnumerable<ValidationResult>` | ValidationResults | Most recent set of validation results. | 


## `FilingStatusTypes`

File processing events.
```csharp
public enum WaESD.Clients.FilingStatus.Models.FilingStatusTypes
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Submitted | Filing has been submitted for the first time. | 
| `1` | FailedValidation | File failed to pass validation. A result set is available containing at least one error. | 
| `2` | Validated | File passed validation. A result set might be available containing only warnings. | 
| `3` | Processing | File has been accepted and is being added to our database and the employers account updated. | 
| `4` | Completed | Filing has been fully processed. Process is complete. | 


## `ValidationResult`

Representation of a error or warning from validation.
```csharp
public class WaESD.Clients.FilingStatus.Models.ValidationResult

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `ValidationResultType` | Level | Result type. | 
| `String` | Message | Text description of validation exception. | 
| `Int32` | Row | Row in validated data where the exception was found. | 


## `ValidationResultType`

Result types from validation.
```csharp
public enum WaESD.Clients.FilingStatus.Models.ValidationResultType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Error | An exception preventing the filing from being processed further. | 
| `1` | Warning | An exception which is worth noting but doesn't prevent further processing of filing. | 


