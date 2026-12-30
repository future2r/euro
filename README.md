# EuroCoins

A Windows app for collecting **euro coins**: all circulation coins of every issuing country and all €2 commemorative
coins, with images from the European Central Bank.

![EuroCoins: the €2 commemorative coins of a sample collection, owned coins ticked, with the details of the selected coin on the right](docs/screenshot.png)

Built with **WinUI 3** (Windows App SDK) and **.NET 10**.

## Requirements

- Windows 11 on x64 or ARM64.
- To build: [.NET SDK 11](https://dotnet.microsoft.com/download) (see `global.json`). No workloads
  or Visual Studio required; Visual Studio 2026 with the WinUI workload works too.

## Build, run and test

```powershell
dotnet build EuroCoins.slnx -p:Platform=x64
dotnet run --project src\EuroCoins -p:Platform=x64
dotnet test --project tests\EuroCoins.Tests
```

On an ARM64 device use `-p:Platform=ARM64`.

## Portable app

```powershell
dotnet publish src\EuroCoins -c Release -p:Platform=x64   -o artifacts\EuroCoins-win-x64
dotnet publish src\EuroCoins -c Release -p:Platform=ARM64 -o artifacts\EuroCoins-win-arm64
```

Each folder is self-contained (.NET and the Windows App SDK included, ReadyToRun): copy it anywhere
and start `EuroCoins.exe`.

Releases: pushing a tag `v1.2.3` builds both folders on GitHub Actions and attaches them as ZIP files
to a GitHub release; the version comes from the tag.

## Catalog

The catalog tool rebuilds `src/EuroCoins/Assets/Catalog` from the ECB's
[directory of euro coins](https://www.ecb.europa.eu/euro/coins/):

```powershell
dotnet run --project tools\EuroCoins.CatalogTool -- update
```

The €2 commemoratives are read from the ECB year pages; the series of circulation coins are curated in
`tools/EuroCoins.CatalogTool/CirculationSeries.cs`. If a download fails, the catalog is left unchanged.

Review the summary of new and removed coins, then build and commit.

## License

Source code: [MIT](LICENSE). Coin images and descriptions © European Central Bank, flags public
domain — see [NOTICE.md](NOTICE.md).
