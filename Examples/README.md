# MetaTrader 5 API examples for C#

| Task | Start with | Requirements |
| --- | --- | --- |
| Tell an offline terminal from a missing connection flag | [Run the account summary checks](https://github.com/MetaRPC/MetaRPC/tree/main/dotnet) | .NET 10 SDK and NuGet restore. All sample data is local. |
| Read balance, equity and free margin | [Find `AccountSummaryAsync` in the account example](LowLevel/Program.LowLevel.cs) | Connected MT5 demo account |
| Subscribe to live updates | [Review the streaming example](LowLevel/Program.Streaming.cs) | Connected MT5 demo account and broker data |
| Install the MT5 SDK | [C# setup and documentation](https://mrpc.pro/sdks/csharp?lang=en&utm_source=github&utm_medium=referral&utm_campaign=dotnet_summary&utm_content=examples_mt5_en&platform=mt5#mt5) | Choose the MT5 section for the gRPC package. |

## Why does my terminal appear offline?

In a connected client, check whether the optional connection flag arrived before reading its value.

```csharp
var data = await acc.AccountSummaryAsync();
if (data is null) throw new InvalidOperationException("Missing account summary");
var state = !data.HasTerminalConnected ? "unknown"
          : data.TerminalConnected ? "online" : "offline";
Console.WriteLine($"{state} | {data.AccountCurrency} | free margin {data.AccountMarginFree:F2}");
```

Handle request failures separately. A failed read should never silently replace the last known balance with zero. Treat a connected status as a snapshot. Check permissions independently.

The local checks use synthetic data. Other examples in this repository can place or close orders. Read the selected example first, use a disposable demo account and keep credentials out of source control. Hosted services can incur charges.

[Return to the MT5 SDK](../README.md) · [Compare MT4 examples](https://github.com/MetaRPC/CSharpMT4/tree/main/examples)
