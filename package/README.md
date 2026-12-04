# MetaRPC.MT5 — .NET client for the MetaTrader 5 API

Connect a .NET application to MetaRPC's hosted MT5 gateway using **gRPC**.
Read account and market data, subscribe to updates, and send trading requests.
REST and WebSocket access use separate interfaces.

## Install

```bash
dotnet add package MetaRPC.MT5
```

## Documentation and examples

- [C# / .NET MT5 documentation](https://metarpc.github.io/CSharpMT5/)
- [Source and runnable examples](https://github.com/MetaRPC/CSharpMT5)
- [Report an SDK issue](https://github.com/MetaRPC/CSharpMT5/issues)
- [API setup and demo-account workflow](https://mrpc.pro/start/api?lang=en&utm_source=nuget&utm_medium=referral&utm_campaign=mt5_package)

Check the connection and method documentation for the package version you use.
Begin with a disposable demo account and a read-only request. The package and
repository examples can differ by version; do not assume every repository helper
is present in an older NuGet release. Keep credentials and customer account data
out of public issues.

## Hosted-service requirements

The .NET client runs separately from the remote terminal. MetaRPC hosts MT5 on
Windows infrastructure; this package does not install MetaTrader or supply broker
access. A compatible broker account, service access and permission for the
requested operation are required. Broker availability and account permissions vary.

Installing the SDK does not include free hosted terminal use.
[Review service pricing](https://mrpc.pro/#pricing) and the
[terminal-cost calculator](https://mrpc.pro/tools/terminal-cost?lang=en&utm_source=nuget&utm_medium=referral&utm_campaign=mt5_package)
before connecting.

Customer-controlled trade copying uses the separate
[copier product and SDKs](https://mrpc.pro/start/copier?lang=en&utm_source=nuget&utm_medium=referral&utm_campaign=mt5_package).
MetaRPC provides APIs and software; it does not hold or manage customer trading funds.
