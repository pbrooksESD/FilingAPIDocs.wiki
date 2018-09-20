## `Phone`

```csharp
public class WaESD.Clients.SinglesFiling.Models.Phone

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `UInt32` | AreaCode | Three digit area code. This field is required. | 
| `UInt32` | Extension | Option extension routing number. | 
| `UInt32` | Prefix | First three digits of number. This field is required. | 
| `UInt32` | Suffix | Phone line number comprised of last four digits. This field is required. | 
| `PhoneNumberType` | Type | Type of phone number. | 


## `PhoneNumberType`

```csharp
public enum WaESD.Clients.SinglesFiling.Models.PhoneNumberType
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Fax |  | 
| `1` | Cell |  | 
| `2` | LandLine |  | 


## `Preparer`

Taw and Wage Preparer information.
```csharp
public class WaESD.Clients.SinglesFiling.Models.Preparer

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Address | Preparers street address. Required. | 
| `String` | City | Preparers city. Required. | 
| `String` | Email | Email for preparer. Required. | 
| `String` | FirstName | First name of preparer. Required. | 
| `String` | LastName | Last name of preparer. Required. | 
| `String` | MiddleName | Middle name of preparer. Required. | 
| `Int32` | PostalCode | Postal code. Required. | 
| `Phone` | PrimaryPhone | Primary phone number. | 
| `RelationToBusiness` | RelateToBusiness | Preparers relationship with the Employer. Required. | 
| `Phone` | SecondaryPhone | Secondary phone number. | 
| `String` | State | State abreviation. Required. | 


## `RelationToBusiness`

Type of relationship to the business.
```csharp
public enum WaESD.Clients.SinglesFiling.Models.RelationToBusiness
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | ThridParty |  | 
| `1` | AccountingFirm |  | 
| `2` | Director |  | 
| `3` | Employee |  | 
| `4` | EmployeeOfParentCorp |  | 
| `5` | Member |  | 
| `6` | None |  | 
| `7` | OfficerOrTrustee |  | 
| `8` | Owner |  | 
| `9` | OwnerOrOfficer |  | 
| `10` | partner |  | 
| `11` | PayrollFirm |  | 
| `12` | President |  | 
| `13` | SecretaryOrTreasurer |  | 
| `14` | TaxPreparer |  | 
| `15` | VicePresident |  | 


## `SubmitRecipt`

```csharp
public class WaESD.Clients.SinglesFiling.Models.SubmitRecipt

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Message |  | 
| `String` | TrackingId |  | 


## `TaxAndWageReport`

Quarterly tax and wage report.
```csharp
public class WaESD.Clients.SinglesFiling.Models.TaxAndWageReport

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ESDNum | Business' ESD number. Required. | 
| `String` | FEINNum | Business' FEIN number. Must have either ESD Number and FEIN or ESD Number and UBI. | 
| `Int32` | NumEmployeeMnth1 | Number of employees in first month of quarter. Required. | 
| `Int32` | NumEmployeeMnth2 | Number of employees in second month of quarter. Required. | 
| `Int32` | NumEmployeeMnth3 | Number of employees in third month of quarter. Required. | 
| `Int32` | NumExemptOfficers | Number of exempt officers the business had for the reporting quarter. Required. | 
| `Preparer` | Preparer | Preparer details. | 
| `Int32` | Qtr | Two digit representation of quarter for which the business is filing. Required. | 
| `List<WageRecord>` | Records | Wage detail records for quarter. | 
| `Decimal` | SumExemptEarnings | Sum of exempt earning for reporting quarter. Required. | 
| `Decimal` | SumStockOptions | Sum of stock options for reporting quarter. Required. | 
| `Decimal` | TotalExcessWages | Business' calculation of total excess wages. Required. | 
| `Decimal` | TotalGrossWages | Business' calculation of total gross wages. Required. | 
| `String` | UBINum | Business' UBI number. Must have either ESD Number and FEIN or ESD Number and UBI. | 
| `Int32` | Year | Four digit representation of year in which the business is filing. Required. | 


## `WageRecord`

Employee wage record information.
```csharp
public class WaESD.Clients.SinglesFiling.Models.WageRecord

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ExcessWages | Employee's excess wages for the reporting period. | 
| `String` | FirstName | Employee's first name. | 
| `String` | Hours | Employee's hours for the reporting period. | 
| `String` | LastName | Employee's last name. | 
| `String` | MiddleName | Employee's middle name. | 
| `Nullable<ZeroHoursResons>` | ReasonForZeroHours | Reason for zero hours on wage record. | 
| `String` | SSN | Employee's SSN | 
| `String` | Suffix | Employee's suffix. | 
| `String` | Wages | Employee's wages for the reporting period. | 


## `ZeroHoursResons`

Options for zero hours on wage record.
```csharp
public enum WaESD.Clients.SinglesFiling.Models.ZeroHoursResons
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Bonus |  | 
| `1` | TipsOrGratuities |  | 
| `2` | SickLeavePayout |  | 
| `3` | CafeteriaPlanOr401k |  | 
| `4` | BackPay |  | 
| `5` | RoyaltiesOrResiduals |  | 
| `6` | SeveranceOrSeparationPayOrSettlement |  | 
| `7` | Commission |  | 
| `8` | CommercialFisherman |  | 
| `9` | MultipleReasons |  | 


