[Fast .NET C# Implementation of ULID for Unity](https://github.com/Cysharp/Ulid) it requirement enable unsafe in its asmdef

Similar api to Guid.

- .Ulid.NewUlid()
- .Ulid.Parse()
- .Ulid.TryParse()
- .new Ulid()
- .ToString()
- .ToByteArray()
- .TryWriteBytes()
- .TryWriteStringify()
- .ToBase64()
- .Time
- .Random

```csharp
var stringId = Ulid.NewUlid().ToString();
```

provide attribute `UlidAttribute` to auto create unique id
