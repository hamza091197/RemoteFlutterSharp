# 🚀 RemoteFlutterSharp

> **Server-driven Flutter UIs powered by .NET** — declare widget trees in C#, serve them dynamically, and render them live in any Flutter app.

[![Build Status](https://github.com/RemoteFlutterSharp/RemoteFlutterSharp/actions/workflows/remote-flutter-sharp.yml/badge.svg)](https://github.com/RemoteFlutterSharp/RemoteFlutterSharp/actions)
[![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![Flutter](https://img.shields.io/badge/Flutter-3.24%2B-02569B?logo=flutter)](https://flutter.dev)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

---

## 🌟 What is RemoteFlutterSharp?

**RemoteFlutterSharp** is a full-stack proof-of-concept that bridges the power of **.NET** and **Flutter** using Google's [Remote Flutter Widgets (RFW)](https://pub.dev/packages/rfw) protocol. It lets you:

- 🖊️ **Declare UI in C#** using a fluent DSL — no Dart needed on the server side
- ⚡ **Serve widget trees dynamically** over HTTP from an ASP.NET Core backend
- 📱 **Render live** in any Flutter host (desktop, mobile, web) without app updates
- 🔁 **Sync events** back to .NET — taps, selections, cart actions — all handled server-side

Think of it as **hot-reload for production**: change your UI logic on the server and every connected Flutter client reflects it instantly.

---

## ✨ Feature Highlights

| 🧩 Feature | 💡 What It Delivers | 🔧 Key Technologies |
|---|---|---|
| **Fluent RFW DSL** | Declare widget trees, events, loops, and iterables with expressive C# helpers (`Widget`, `List`, `For`, `Event`) | .NET 8, `RemoteFlutterSharp.Rfw` |
| **XAML Authoring** | Build remote widget libraries from declarative XAML parsed via XamlX at runtime | `RemoteFlutterSharp.Xaml`, XamlX |
| **Dynamic Content Builder** | Produce RFW-compliant JSON payloads with strongly typed catalog data (cart payloads, highlights, specs) | `DynamicContentBuilder`, System.Text.Json |
| **Sample Catalog Server** | Hosts `/api/rfw/library`, `/api/rfw/data`, `/api/rfw/product/{id}`, `/api/rfw/event` and enriched cart endpoints | ASP.NET Core Minimal APIs |
| **Flutter Host App** | Fetches remote bundles, handles catalog/cart navigation, animates transitions, and surfaces event feedback | Flutter 3.24+, `package:rfw`, `http` |
| **Remote CRUD** | `ProductManagerScreen` fires `catalog.create/update/delete` events; server-side C# mutations keep UI in sync | `CatalogData`, ASP.NET Core |
| **CLI Export Tooling** | Generates standalone `.rfwtxt` + JSON assets for offline packaging or integration testing | `RemoteFlutterSharp.Tools` |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     .NET 8 Backend                      │
│                                                         │
│  ┌──────────────┐   ┌──────────────┐  ┌─────────────┐  │
│  │  C# / XAML   │──▶│   RFW DSL    │──▶│  ASP.NET    │  │
│  │    Author    │   │   Builder    │  │  Core APIs  │  │
│  └──────────────┘   └──────────────┘  └──────┬──────┘  │
└────────────────────────────────────────────────┼────────┘
                                                 │ HTTP
                          ┌──────────────────────▼──────┐
                          │        Flutter Host          │
                          │                             │
                          │  fetch → parse → render     │
                          │  RemoteWidget + Runtime      │
                          │  events → POST /api/rfw/... │
                          └─────────────────────────────┘
```

### 🔬 How it works

1. **Library Generation** — The C# DSL (`Widget`, `Event`, `For`) builds `RemoteWidgetLibrary` instances describing catalog, cart, and navigation trees, then serializes them to `.rfwtxt` format.
2. **Server Delivery** — ASP.NET Core Minimal APIs expose `/api/rfw/library`, `/api/rfw/data`, and `/api/rfw/event`. Flutter stays in sync via simple HTTP calls.
3. **Flutter Consumption** — The host fetches library/data payloads, registers the remote library with `Runtime`, and renders `RemoteWidget` subtrees inside `AnimatedSwitcher` for smooth transitions.
4. **Event Round-trip** — User interactions (tap, select, buy) are forwarded to the .NET server, enabling telemetry, CRUD operations, and UI refresh without shipping a new app build.

---

## 📂 Repository Layout

```
RemoteFlutterSharp/
├── 📄 RemoteFlutterSharp.sln           # Solution file (libraries, samples, tools, tests)
├── 📁 src/
│   └── RemoteFlutterSharp/             # Core DSL + builders
│       ├── Rfw/                        # RFW DSL expressions and writer
│       └── Dynamic/                    # Dynamic content builder
├── 📁 samples/
│   ├── RemoteFlutterSharp.RemoteUi/    # Catalog remote UI definitions (C# DSL)
│   ├── RemoteFlutterSharp.RemoteUi.Xaml/  # XAML-based remote UI variant
│   └── RemoteFlutterSharp.SampleServer/   # ASP.NET Core backend (HTTP API)
├── 📁 flutter/
│   └── remote_flutter_host/            # Flutter desktop/mobile/web host app
├── 📁 tools/
│   └── RemoteFlutterSharp.Tools/       # CLI for exporting remote UI artifacts
├── 📁 docs/                            # Architecture notes, design decisions, roadmap
├── 📁 tests/                           # .NET unit tests
└── 📁 .github/workflows/               # CI/CD pipelines
```

---

## ⚙️ Prerequisites

Before getting started, make sure you have the following installed:

| Requirement | Version | Check |
|---|---|---|
| **.NET SDK** | 8.0 or newer | `dotnet --version` |
| **Flutter SDK** | 3.24 or newer | `flutter --version` |
| **Dart** | 3.3 or newer | `dart --version` |
| **Xcode CLI Tools** | Latest | macOS only, for desktop builds |

> 💡 No Node.js, Yarn, or other JavaScript tooling is required.

---

## 🚀 Getting Started

### 1️⃣ Clone the repository

```bash
git clone https://github.com/RemoteFlutterSharp/RemoteFlutterSharp.git
cd RemoteFlutterSharp
```

### 2️⃣ Restore dependencies

```bash
# .NET dependencies
dotnet restore RemoteFlutterSharp.sln

# Flutter dependencies
cd flutter/remote_flutter_host
flutter pub get
cd ../..
```

### 3️⃣ Start the sample server (Terminal 1)

```bash
dotnet run --project samples/RemoteFlutterSharp.SampleServer/RemoteFlutterSharp.SampleServer.csproj
```

> The server listens on **`http://localhost:5209`** by default.  
> Override with `ASPNETCORE_URLS` for custom ports or network interfaces.

### 4️⃣ Launch the Flutter host (Terminal 2)

```bash
cd flutter/remote_flutter_host
flutter run -d macos --dart-define=REMOTE_FLUTTER_SERVER=http://localhost:5209
```

> Swap `-d macos` with `-d windows`, `-d linux`, `-d chrome`, or an emulator/device ID as needed.

---

## 🔨 Build Instructions

| 🎯 Target | ⚡ Command |
|---|---|
| Build all .NET projects | `dotnet build RemoteFlutterSharp.sln` |
| Build sample server only | `dotnet build samples/RemoteFlutterSharp.SampleServer/RemoteFlutterSharp.SampleServer.csproj` |
| Flutter macOS (debug) | `flutter build macos` |
| Flutter Android APK | `flutter build apk` |
| Flutter iOS | `flutter build ios` |
| Flutter Web | `flutter build web` |

Artifacts land under `bin/Debug` (.NET) or `build/` (Flutter) respectively.

---

## 🧪 Testing & Quality

### .NET unit tests

```bash
dotnet test RemoteFlutterSharp.sln
```

### Flutter widget & unit tests

```bash
cd flutter/remote_flutter_host
flutter test
```

### Endpoint smoke tests (server must be running)

```bash
# Fetch the remote widget library
curl http://localhost:5209/api/rfw/library

# Fetch the dynamic data payload
curl http://localhost:5209/api/rfw/data | jq '.'

# Fetch a single product
curl http://localhost:5209/api/rfw/product/1 | jq '.'
```

### CLI export smoke test

```bash
dotnet run --project tools/RemoteFlutterSharp.Tools/RemoteFlutterSharp.Tools.csproj -- --output artifacts/remote-ui
ls artifacts/remote-ui
```

---

## 🎨 Customising the Remote UI

### 🖊️ C# DSL approach

Edit `samples/RemoteFlutterSharp.RemoteUi/CatalogRemoteUi.cs` to compose new widget trees, events, or navigation flows. The DSL gives you full IntelliSense and compile-time safety.

### 📄 XAML approach

Author remote layouts in XAML under `samples/RemoteFlutterSharp.RemoteUi.Xaml/`. This variant is served by default. Use `/api/rfw/library?variant=csharp` to return the pure C# DSL version.

### 📦 Data layer

Extend `CatalogData.cs` with additional catalog items, localized strings, or richer metadata. Dynamic maps are schema-validated before delivery to the Flutter host.

### 🔁 Re-exporting assets

```bash
dotnet run --project tools/RemoteFlutterSharp.Tools/RemoteFlutterSharp.Tools.csproj -- --output artifacts/remote-ui
```

Use the exported `.rfwtxt` + JSON files for offline packaging or integration with other Flutter clients.

---

## 🔄 Continuous Integration

GitHub Actions workflows under `.github/workflows/` automatically:

- ✅ Build and test .NET solution on every push/PR
- ✅ Run Flutter widget tests and build macOS app
- ✅ Package and publish server + remote-UI artifacts on merge to `main`

Extend the matrix to add Windows, Linux, Android, or iOS build targets as your release strategy evolves.

---

## 🛠️ Troubleshooting

| ❓ Issue | ✅ Solution |
|---|---|
| `flutter: command not found` | Add `flutter/bin` to your `PATH`, then run `flutter doctor` |
| macOS sandbox networking error | Ensure entitlements enable HTTP client/server; sync if you changed the bundle ID |
| Port already in use | Override with `ASPNETCORE_URLS=http://localhost:XXXX` and update `--dart-define` accordingly |
| CORS errors from Flutter | The sample server has permissive CORS enabled for local dev by default |
| `dotnet restore` fails | Run `git submodule update --init --recursive` to fetch the XamlX submodule |

---

## 📚 Further Reading

| 📄 Document | 📋 Purpose |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Solution overview and component responsibilities |
| [`docs/implementation-plan.md`](docs/implementation-plan.md) | Backlog of enhancements and milestones |
| [`docs/productization-plan.md`](docs/productization-plan.md) | Roadmap for production-readiness |
| [`samples/RemoteFlutterSharp.RemoteUi/`](samples/RemoteFlutterSharp.RemoteUi/) | Live examples of authoring RFW widgets in C# |

---

## 🔗 Resources

- 🐦 **Flutter SDK & Docs** — https://flutter.dev
- 📦 **Remote Flutter Widgets (`rfw`)** — https://pub.dev/packages/rfw
- 🔵 **.NET 8 SDK** — https://learn.microsoft.com/dotnet/core/whats-new/dotnet-8
- 🎯 **ASP.NET Core Minimal APIs** — https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ using .NET & Flutter**

*If you find this project useful, consider giving it a ⭐ on GitHub!*

</div>
