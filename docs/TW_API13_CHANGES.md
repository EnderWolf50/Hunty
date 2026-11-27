# Hunty Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/Infiziert90/Hunty> (remote `origin`, default branch `master`).
- Base: `e399680632b0bbab42834ec27103784be851644c` ("bump", committed 2025-08-31). No tag. At this commit `Hunty/Hunty.csproj` uses `Dalamud.NET.Sdk/13.0.0` and `Version` 1.3.5.2; `Hunty/Hunty.json` sets no `DalamudApiLevel`.
- Evidence: the next upstream commit moving `Dalamud.NET.Sdk` is `518f87340357c433f5c0d8ea4af8c8640af1da17` ("- API 14", 2025-12-19), whose first parent is the base. It moves the SDK from `13.0.0` to `14.0.1`.
- Other remotes compared: none.
- Local commits on `api13`: none.

## Changes

None. The branch is the upstream base unchanged.

## Build and package

Build command: Not recorded.

Last verified build: Not recorded.

Deployed copy (manifest file dated 2026-08-12):

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 1.3.5.2.

## Runtime verification

Confirmed in game: Not recorded.

Pending: plugin load in the Taiwan client.

## Rebase policy

The base is the first parent of the API 14 transition `518f873`, so no newer upstream `master` revision stays on API 13. Take a later upstream fix only as an individual cherry-pick that keeps `Dalamud.NET.Sdk/13.0.0`. Before replacing or rebasing, list local commits with `git log --oneline HEAD --not --remotes`.
