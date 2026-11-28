# Agent Guide

## Project overview

- This is a legacy Universal Windows Platform (UWP) app targeting Windows 10 SDK `10.0.19041.0`, minimum `10.0.18362.0`.
- Open and build `BluetoothLEExplorer/BluetoothLEExplorer.sln` in Visual Studio. The solution contains the main app and unit tests plus the reusable GATT projects.
- The app is C# with XAML. It uses `Template10`, the Windows 10 Bluetooth APIs, and AppContainer/UWP capabilities.

## Repository layout

- `BluetoothLEExplorer/BluetoothLEExplorer/` - main UWP application.
  - `Views/` - XAML views and code-behind.
  - `ViewModels/` - app view models.
  - `Models/` - observable Bluetooth, GATT, and application state objects.
  - `Services/` - dispatcher, settings, advertisement, GATT UUID, toast, and conversion helpers.
- `GattServicesLibrary/` - reusable UWP GATT service and characteristic implementations.
- `BluetoothLEExplorer/GattHelper/` - `IBuffer` and primitive conversion utilities.
- `SortedObservableCollection/` - reusable sorted collection implementation.
- `BluetoothLEExplorer/BluetoothLEExplorerUnitTests/` - MSTest UWP unit-test project.

## Build and test

- Use Visual Studio/MSBuild for builds. A Visual Studio Developer PowerShell command is:

  `msbuild .\BluetoothLEExplorer\BluetoothLEExplorer.sln /m /p:Configuration=Debug /p:Platform=x64`

- Supported app configurations include `x86`, `x64`, and `ARM`.
- Run tests through Visual Studio Test Explorer or deploy/run the `BluetoothLEExplorerUnitTests` UWP test app. The project uses MSTest 1.1.17 and the Universal Test Platform.
- Do not substitute `dotnet build` for the solution unless the legacy UWP/MSBuild toolchain has been confirmed to support it in the current environment.

## Bluetooth and GATT conventions

- Keep Windows Bluetooth API usage in models or GATT-specific services rather than adding low-level device calls to XAML code-behind.
- Preserve resource lifetime and cleanup behavior. App suspension and release paths must stop advertising and release active Bluetooth resources.
- Keep GATT UUID and characteristic parsing consistent with `GattUuidsService` and the reusable GATT library.
- Use `GattHelper.Converters.GattConvert` for conversions between `IBuffer`, byte arrays, strings, primitives, and hexadecimal values.
- When changing byte-order or buffer behavior, add or update MSTest coverage in `BluetoothLEExplorerUnitTests/UnitTest.cs`.

## Editing conventions

- Follow the existing namespace, file, and MVVM organization. XAML and code-behind belong under `Views`; state and Bluetooth wrappers belong under `Models` or `Services`.
- Preserve the old UWP project format and Target Platform settings unless the requested change is explicitly a modernization.
- Use focused edits. Generated `bin/`, `obj/`, `.vs/`, and package output directories are not source files.
- For security reports, follow [SECURITY.md](SECURITY.md); do not create public issues for vulnerabilities.

## Environment pitfall

- The repository is primarily C#; MinGW or GCC/C/C++ IntelliSense headers are not build dependencies. The workspace-local C/C++ settings must not be used to parse `Windows.Devices.Bluetooth` as a C++ project.
- Do not edit SDK headers in response to IntelliSense diagnostics. Diagnose the VS Code C/C++ configuration or language mode instead, and verify against the actual UWP MSBuild build.
