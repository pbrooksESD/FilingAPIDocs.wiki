## `TaxAndWageInfoClient`

Client provides information regarding tax rates and business identifiers.
```csharp
public class WaESD.Clients.BusinessInfo.TaxAndWageInfoClient
    : ClientBase

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Task<TaxRateReport>` | GetTaxRate(`TaxRateQuery` query) | Get tax rate calculated for a business at a given point in time. | 
| `Task<IEnumerable<TaxRateReport>>` | GetTaxRates(`IEnumerable<TaxRateQuery>` queries) | Get the tax rate for multiple businesses. Optimized to run faster than individually running each query. | 


