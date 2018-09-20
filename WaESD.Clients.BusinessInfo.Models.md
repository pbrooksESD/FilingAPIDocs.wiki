## `TaxRateQuery`

Query for getting the specified accounts tax rate at the given point in time.
```csharp
public class WaESD.Clients.BusinessInfo.Models.TaxRateQuery

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ESDNum | 12 digit ESD number of employer to query against. | 
| `Int32` | Year | Year in question. | 


## `TaxRateReport`

Report detailing the taxrate
```csharp
public class WaESD.Clients.BusinessInfo.Models.TaxRateReport

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ESDNum | ESD number tax rate is associated with. | 
| `String` | FEINNum | FEIN number tax rate is associated with. | 
| `Nullable<Decimal>` | TaxRate | Tax rate. If no tax rate exists for the specified time period this will be null. | 
| `String` | UBINum | UBI number tax rate is associated with. | 
| `Nullable<Int32>` | Year | Year to which the tax rate applied. | 


