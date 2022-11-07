# Tox Vent

A RimWorld mod that adds a vent connected to canisters of pressurized tox gas.

<!-- DESCRIPTION:START -->
A vent that produces toxic gas.

- Connected to canisters of pressurized liquid gas that must be refilled with chemfuel from time to time.
- When switched on, it slowly fills the room in front of it with tox gas.
- Requires the **Tox gas** research (Biotech).

### Links

- [Source code](https://github.com/SlavRim/ToxVent)
<!-- DESCRIPTION:END -->

## Supported versions

<!-- VERSIONS:START -->
| Configuration | Game | Target framework | Reference package |
|---|---|---|---|
| `1.4` / `1.4_DEBUG` | 1.4 | `net48` | `Krafs.Rimworld.Ref 1.4.3901` |
| `1.5` / `1.5_DEBUG` | 1.5 | `net48` | `Krafs.Rimworld.Ref 1.5.4409` |
| `1.6` / `1.6_DEBUG` | 1.6 | `net48` | `Krafs.Rimworld.Ref 1.6.4871` |
| `1.7` / `1.7_DEBUG` | 1.7 | `net10.0` | `Krafs.Rimworld.Ref 1.7.5028` |
<!-- VERSIONS:END -->

## Development

Built with the [SlavRim Mod SDK](https://github.com/SlavRim/ModSdk), from the
[ExampleMod](https://github.com/SlavRim/ExampleMod) template. Requires the .NET SDK 10.

```powershell
dotnet tool restore
dotnet tool run rim-mod-tool setup     # detect RimWorld, write LocalPaths.props and launch profiles
dotnet tool run rim-mod-tool build     # build and deploy
dotnet tool run rim-mod-tool verify    # build Release and validate the output
```

`versions.json` lists the supported game versions; after editing it, or the description
above, run `dotnet tool run rim-mod-tool sync`. See `AGENTS.md` for the full workflow.
