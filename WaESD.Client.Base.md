## `ClientBase`

Base client implementation for interacting with API.
```csharp
public abstract class WaESD.Client.Base.ClientBase

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `HttpClient` | client | HttpClient instance. | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Uri` | buildUrl(`String` path) | Generate URL for this endpoint | 
| `Task<Res>` | Get(`String` path) | Send get request to server | 
| `Task<T>` | getValue(`HttpResponseMessage` response) |  | 
| `Task<HttpResponseMessage>` | Post(`String` path, `Req` req) | Post model to server for validation. | 


## `TargetEnvironment`

Environment being target by the client. Translated into a URL as part of release process.
```csharp
public enum WaESD.Client.Base.TargetEnvironment
    : Enum, IComparable, IFormattable, IConvertible

```

Enum

| Value | Name | Summary | 
| --- | --- | --- | 
| `0` | Local | Local development environment. | 
| `1` | Development | Development cloud environment. | 
| `2` | Test | Test cloud environment. | 
| `3` | Production | Production cloud environment. | 


