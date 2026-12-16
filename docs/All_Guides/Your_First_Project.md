# Your First Project in 10 Minutes (C#)

> **Hands-on Quick Start** - Create a working trading project with MetaTrader 5 and CSharpMT5 from scratch.

---

## Step 0: Obtain Your API Key

To connect to MetaRPC endpoints (`mt5.mrpc.pro:443`), obtain your API key:

1. Register for free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_signup&utm_content=csharpmt5_en).

2. Generate your API token in your dashboard at [https://mrpc.pro/my](https://mrpc.pro/my).

3. Set your token in your environment or connection config.

---

## Step 1: Create Your Project

Create a new directory for your trading bot:

```bash
mkdir my_csharpmt5_bot
cd my_csharpmt5_bot
```

Install the package:

```bash
dotnet add package MetaRPC.MT5
```

---

## Step 2: Write Your Trading Code

Create your main application file and paste the following snippet:

```csharp
using mt5_term_api;
using MetaRPC.CSharpMT5;

// user / password / serverName from your MT5 demo account;
// grpcServer e.g. "https://mt5.mrpc.pro:443"; apiKey your MetaRPC key (or null for env/TRIAL).
// Session ID generation on Connect and authentication are handled automatically.
var account = new MT5Account(user, password, grpcServer, apiKey);
await account.ConnectByServerNameAsync(serverName, baseChartSymbol: "EURUSD", timeoutSeconds: 30);

var summary = await account.AccountSummaryAsync();
Console.WriteLine($"Balance: {summary.AccountBalance}, Equity: {summary.AccountEquity}");

await account.DisconnectAsync();
```

---

## Step 3: Run the Program

Run your application:

```bash
dotnet run
```

Expected output:

```
Balance: 10000.00, Equity: 10000.00
```

---

## 🚀 Next Steps

Congratulations! You have successfully established a direct gRPC connection to MetaTrader 5. Next:

- Explore **[gRPC Streaming](./GRPC_STREAM_MANAGEMENT.md)** to listen to live ticks.
- Check the **[API Reference](../MT5Account/MT5Account.Master.Overview.md)** for the full set of low-level terminal methods (~45, each with async + sync variants).
- Learn about high-level risk management and convenience helpers in **[MT5Sugar](../MT5Sugar/MT5Sugar.API_Overview.md)**.
