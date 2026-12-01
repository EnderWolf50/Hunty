# Hunty Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/Infiziert90/Hunty> (remote `upstream`, default branch `master`). The fork is remote `origin`.
- Base: `e399680632b0bbab42834ec27103784be851644c` ("bump", committed 2025-08-31). No tag. At this commit `Hunty/Hunty.csproj` uses `Dalamud.NET.Sdk/13.0.0` and `Version` 1.3.5.2; `Hunty/Hunty.json` sets no `DalamudApiLevel`.
- Evidence: the next upstream commit moving `Dalamud.NET.Sdk` is `518f87340357c433f5c0d8ea4af8c8640af1da17` ("- API 14", 2025-12-19), whose first parent is the base. It moves the SDK from `13.0.0` to `14.0.1`.
- Other remotes compared: none.
- Local source changes on `api13` are listed below.

## Changes

- Added Taiwan Traditional Chinese interface resources, localized the manifest, and mapped Dalamud's `tw` to `zh-TW`. The neutral resources provide the English interface.
- Traditional Chinese kept-English decisions (2026-12-01): replaced `Teleport` with `傳送` in `Hunty/Resources/Language.zh-TW.resx` (`Teleport plugin is not responding` → `傳送插件沒有回應`).

## Build and package

Build command, run from the repository root:

```bash
dotnet restore Hunty/Hunty.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build Hunty/Hunty.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

Last verified build: 2026-11-27, commit `f86877847`:

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 1.3.5.2.
- Package: `Hunty/bin/Release/Hunty/latest.zip`.
- `latest.zip` SHA-256: `d4f4f6382eb4f6ef0879e4054c78548168117afd7a4fdb8660e7e825227d7e42`.

Earlier deployed copy (manifest file dated 2026-08-12; not redeployed on 2026-11-27):

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 1.3.5.2.

## Runtime verification

Confirmed in game: Not recorded.

Pending: load Hunty in the Taiwan client with Dalamud's language set to `tw` and check the translated windows, command help, and teleport error. Switch Dalamud to English and verify that those strings return to English.

Pending (kept-English decisions): with Dalamud's language set to `tw`, verify the teleport error reads `傳送插件沒有回應`, and reverts to `Teleport plugin is not responding` under English.

## Rebase policy

The base is the first parent of the API 14 transition `518f873`, so no newer upstream `master` revision stays on API 13. Take a later upstream fix only as an individual cherry-pick that keeps `Dalamud.NET.Sdk/13.0.0`. Before replacing or rebasing, list local commits with `git log --oneline HEAD --not --remotes`.
