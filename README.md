# Scope Streaming

[![TAM - API](https://img.shields.io/static/v1?label=TAM&message=API&color=b51839)](https://www.triamec.com/en/tam-api.html)

> [!NOTE]
> We have deprecated the [Triamec.Tam.UI NuGet](https://www.nuget.org/packages/Triamec.Tam.UI), so the APIs used in this sample code are no longer accessible with new releases. Contact support if you are about to modernize your application and need to process scope streaming files.

Process `.TAMpbf` files produced with the *TAM System Explorer* *Scope* according to [application note AN132 TAM System Explorer Data Export and Import](https://www.triamec.com/en/documents.html).

This sample can be taken as a template to start with. Without modification, the output just looks like this:

```
Processed 100000 samples.
Processed 100000 samples.
Processed 100000 samples.
Processed 100000 samples.
Processed 100000 samples.
Processed 100000 samples.
Processed 100000 samples.
Processed 100000 samples.
Processed 59995 samples.
```

If `exportToCsv` is set to `true`, the data is exported as `CSV` in the same fashion as the *TAM System Explorer* does it.

## Acquiring Data Programmatically

Instead of using the *TAM System Explorer* *Scope* for acquiring data from the drive, consider a simplified workflow where you directly acquire data in a C# application.
This is what the [Acquisition sample](https://github.com/triamec/acquisition) demonstrates.
