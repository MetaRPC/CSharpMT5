# CSharpMT5 SDK — Cloud .NET / C# SDK for MetaTrader 5 (MT5)

[![NuGet](https://img.shields.io/nuget/v/MetaRPC.MT5.svg)](https://www.nuget.org/packages/MetaRPC.MT5)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docs](https://img.shields.io/badge/docs-CSharpMT5-0083ff.svg)](https://metarpc.github.io/CSharpMT5/)
[![Cloud](https://img.shields.io/badge/VPS-Not_Required-success.svg)](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_home&utm_content=csharpmt5_en)
[![Platform](https://img.shields.io/badge/.NET-8.0%20|%209.0%20|%2010.0-purple.svg)](https://dotnet.microsoft.com/)

> **C# / .NET client for the MetaRPC MetaTrader 5 gRPC API.**
> Read account data, stream prices and send trading requests from your application on Windows, macOS or Linux. MetaRPC runs the remote MT5 terminal on Windows; broker access, account permissions and service availability still apply.

**Test a connected demo terminal.** [Read the account summary with C# over REST](https://mrpc.pro/sdks/csharp?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_en&platform=mt5#request). [Preview the C# REST request](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt5--csharp%22) without credentials, or run it on your server with your API key and MT5 terminal ID. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_en) from Germany and Singapore.

**Migrating a REST quote reader?** [Compare the MT4 and MT5 paths with C#](https://github.com/MetaRPC/MetaRPC/tree/main/api-clients#compare-rest-paths-in-c). The example reads public OpenAPI documents without credentials. It runs separately from this gRPC SDK.

In VS Code, use the [read-only C# snippet](https://github.com/MetaRPC/MetaRPC/tree/main/editor) `mrpc-mt5` to check a connected demo terminal. It prints only the HTTP status. Without a terminal, use the [MetaTrader documentation MCP server](https://github.com/MetaRPC/MetaRPC/tree/main/docs-mcp#vs-code) to compare `GET /SymbolInfoTick` in MT5 with `GET /Quote` in MT4.

[Check five sample quotes in C#](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoiY3NoYXJwIiwic291cmNlIjoiLy8gTWV0YVJQQyB8IFN5bnRoZXRpYyBxdW90ZXMgaW4gaW50ZWdlciBwb2ludHMsIHRpbWVzIGluIG1zLiBObyBhY2NvdW50IG5lZWRlZC5cbnVzaW5nIFN5c3RlbTtcblxuY2xhc3MgUXVvdGVcbntcbiAgICBzdGF0aWMgc3RyaW5nIENoZWNrKGludCBiaWQsIGludCBhc2ssIGxvbmcgYWdlTXMpXG4gICAge1xuICAgICAgICBpZiAoYWdlTXMgPCAwKSByZXR1cm4gXCJmdXR1cmVcIjtcbiAgICAgICAgaWYgKGFnZU1zID4gMjAwMCkgcmV0dXJuIFwic3RhbGVcIjtcbiAgICAgICAgaWYgKGFzayA8IGJpZCkgcmV0dXJuIFwiY3Jvc3NlZFwiO1xuICAgICAgICByZXR1cm4gJFwic3ByZWFkPXthc2sgLSBiaWR9XCI7XG4gICAgfVxuXG4gICAgc3RhdGljIHZvaWQgTWFpbigpXG4gICAge1xuICAgICAgICBmb3JlYWNoICh2YXIgKGJpZCwgYXNrLCB0aW1lKSBpbiBuZXdbXSB7XG4gICAgICAgICAgICAoMTA4NDIwLDEwODQzMiw5ODAwKSwgKDEwODQyMCwxMDg0MzIsNzk5OSksXG4gICAgICAgICAgICAoMTA4NDMyLDEwODQyMCw5OTAwKSwgKDEwODQyMCwxMDg0MzIsMTAwMDEpLFxuICAgICAgICAgICAgKDEwODQyMCwxMDg0MjAsODAwMClcbiAgICAgICAgfSlcbiAgICAgICAgICAgIENvbnNvbGUuV3JpdGVMaW5lKENoZWNrKGJpZCwgYXNrLCAxMDAwMEwgLSB0aW1lKSk7XG4gICAgfVxufVxuIiwiZXhlY3V0b3JzIjpbeyJjb21waWxlciI6eyJpZCI6ImRvdG5ldDEwMGNzaGFycGNvcmVjbHIiLCJsaWJzIjpbXSwib3B0aW9ucyI6IiJ9LCJzdGRpbiI6IiIsImFyZ3VtZW50cyI6IiJ9XX1dfQ==) in Compiler Explorer. See how a stale MT5 tick differs from a crossed quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check). [Check a live MT5 tick with ReadTicks](docs/MT5Sugar/5.%20Streams_Helpers/ReadTicks.md).

<details>
<summary>Read-only guide in 16 languages</summary>

[English](https://mrpc.pro/sdks/csharp?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_en&platform=mt5#request) · [Русский](https://mrpc.pro/sdks/csharp?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_ru&platform=mt5#request) · [中文](https://mrpc.pro/sdks/csharp?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_zh&platform=mt5#request) · [日本語](https://mrpc.pro/sdks/csharp?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_ja&platform=mt5#request) · [한국어](https://mrpc.pro/sdks/csharp?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_ko&platform=mt5#request) · [Español](https://mrpc.pro/sdks/csharp?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_es&platform=mt5#request) · [हिन्दी](https://mrpc.pro/sdks/csharp?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_hi&platform=mt5#request) · [Français](https://mrpc.pro/sdks/csharp?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_fr&platform=mt5#request) · [العربية](https://mrpc.pro/sdks/csharp?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_ar&platform=mt5#request) · [Português](https://mrpc.pro/sdks/csharp?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_pt&platform=mt5#request) · [ไทย](https://mrpc.pro/sdks/csharp?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_th&platform=mt5#request) · [বাংলা](https://mrpc.pro/sdks/csharp?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_bn&platform=mt5#request) · [اردو](https://mrpc.pro/sdks/csharp?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_ur&platform=mt5#request) · [Tiếng Việt](https://mrpc.pro/sdks/csharp?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_vi&platform=mt5#request) · [Türkçe](https://mrpc.pro/sdks/csharp?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_tr&platform=mt5#request) · [Bahasa Indonesia](https://mrpc.pro/sdks/csharp?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=csharpmt5_id&platform=mt5#request)

</details>

---

## ⚡ Why MetaRPC CSharpMT5?

- **Hosted terminal**: Run your C# / .NET application separately from the managed MT5 terminal. Check the [service pricing](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_pricing&utm_content=csharpmt5_en#pricing) and [terminal-cost calculator](https://mrpc.pro/tools/terminal-cost?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_cost&utm_content=csharpmt5_en) before connecting.
- **gRPC transport**: Read data and send requests through the hosted gateway. End-to-end timing depends on the network, broker and operation; measure it with your own demo account.
- **Broker compatibility**: Verify the exact server name, account type and permitted operations with a disposable demo account. Availability can differ between brokers and their accounts.
- **Automatic Session Management**: Session GUID (`id`) is generated automatically by the server upon connection and attached to all subsequent requests.
- **Modern Async/Await**: Strongly-typed async methods with automatic reconnects and stream multiplexing.

---

## 📦 Installation

```bash
dotnet add package MetaRPC.MT5
```

---

## 🏃 How to Run Examples

**Zero pending orders, two positions.** The [offline migration notebook in 16 languages](https://github.com/MetaRPC/MetaRPC/tree/main/migration) shows how a dashboard can miss both positions when porting an MT4 order table to MT5. Compare the two REST replies before mapping fields into your own model. No terminal or credentials are required.

Clone the repository and run the examples out-of-the-box:

```bash
git clone https://github.com/MetaRPC/CSharpMT5.git
cd CSharpMT5
dotnet restore

# 1. Run with default TRIAL key:
dotnet run -- 1

# 2. Or pass your MetaRPC API key directly as an argument:
dotnet run -- 1 your_api_key_here

# 3. Or use the MRPC_API_KEY environment variable:
export MRPC_API_KEY="your_api_key_here"        # Windows CMD: set MRPC_API_KEY=your_api_key_here
dotnet run -- 1                                # Windows PowerShell: $env:MRPC_API_KEY="your_api_key_here"
```

---

## 🚀 Quick Start

```csharp
using System;
using System.Threading.Tasks;
using MetaRPC.CSharpMT5;

class Program
{
    static async Task Main(string[] args)
    {
        // 1. Initialize account credentials
        // Sign up at https://mrpc.pro/signup to get your free API key
        var account = new MT5Account(
            user: 12345678,                          // MT5 Login
            password: "your_mt5_password",            // MT5 Password
            grpcServer: "https://mt5.mrpc.pro:443",   // Cloud gRPC Endpoint
            apiKey: "your_mrpc_api_key"               // From https://mrpc.pro/my
        );

        // 2. Connect by broker server name
        Console.WriteLine("Connecting to MetaTrader 5 Cloud...");
        await account.ConnectByServerNameAsync("MetaQuotes-Demo", baseChartSymbol: "EURUSD", timeoutSeconds: 30);
        Console.WriteLine("Connected successfully!");

        // 3. Get real-time account summary
        var summary = await account.AccountSummaryAsync();
        Console.WriteLine($"Balance:  {summary.AccountBalance:N2} {summary.AccountCurrency}");
        Console.WriteLine($"Equity:   {summary.AccountEquity:N2} {summary.AccountCurrency}");
        Console.WriteLine($"Leverage: 1:{summary.AccountLeverage}");
    }
}
```

---

## 🔑 Getting Your API Key & Free Trial

1. **Sign Up**: Create your free account at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=csharpmt5_en).
2. **Copy API Key**: Open your portal dashboard at [https://mrpc.pro/my](https://mrpc.pro/my) and grab your personal API token.
3. **Connect**: Pass your key in code or set the `MRPC_API_KEY` environment variable:
   ```bash
   export MRPC_API_KEY="your_api_token_here"
   ```

---

## 🌐 Production Endpoints

| Environment | Host / URL | Port | Protocol | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **MT5 Production gRPC** | `mt5.mrpc.pro` | `443` | TLS / gRPC | High-throughput trading & streaming |
| **Interactive API UI (Swagger)** | [https://mt5.mrpc.pro/apiui](https://mt5.mrpc.pro/apiui) | `443` | HTTPS / REST | Interactive REST endpoints & testing |
| **Portal Dashboard** | [https://mrpc.pro/my](https://mrpc.pro/my) | `443` | HTTPS | Manage terminals, copiers & keys |
| **Account Registration** | [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=csharpmt5_en) | `443` | HTTPS | Create an account; hosted usage has separate service charges |

---

## Broker and service requirements

Use the exact MT5 broker server and credentials for the account you intend to test. Confirm read access, symbol availability, trading permissions and market hours before sending orders. A connection to one server does not establish support for every broker or prop-firm account.

This SDK uses gRPC. The REST API and its interactive console are separate interfaces; REST headers and examples are not interchangeable with gRPC method calls and metadata.

MetaRPC provides APIs and software infrastructure. It does not hold or manage customer trading funds or provide investment advice. The open-source SDK licence does not include free hosted terminal usage.

---

## 📚 Complete Documentation & Guides

- 📖 [Comprehensive Documentation](https://metarpc.github.io/CSharpMT5/)
- 🚀 [Quick Start & First Project](https://metarpc.github.io/CSharpMT5/All_Guides/Your_First_Project/)
- 📡 [Live Market Data & gRPC Streaming](https://metarpc.github.io/CSharpMT5/All_Guides/GRPC_STREAM_MANAGEMENT/)
- 💼 [Account Management & Order Execution](https://metarpc.github.io/CSharpMT5/MT5Account/MT5Account.Master.Overview/)
- 📊 [Return Codes & Error Handling](https://metarpc.github.io/CSharpMT5/All_Guides/RETURN_CODES_REFERENCE/)

---

## 📄 License

This SDK is open-sourced under the [MIT License](LICENSE).  
Cloud infrastructure and API services are operated by [MetaRPC](https://mrpc.pro/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_home&utm_content=csharpmt5_en).
