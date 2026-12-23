# ShAK-12-Sys

SPT 5.0.0 server mod by **Avehulian**.

## What it adds

- ASh-12 12.7x55 full-size sound suppressor
- ASh-12 full-size sight carry handle
- MTs-558 12.7x55 muzzle brake-compensator
- MTs-558 barrel handguard
- 12.7x55mm PS12 Sabot cartridge

The parts are sold by Mechanic and the ammunition by Skier. Handbook entries, flea prices, English/Chinese locales, weapon/magazine compatibility and custom asset bundles are included.

## Installation

Copy the `ShAK-12-Sys` folder into `SPT_Runtime/user/mods/` so the layout is:

```
user/mods/ShAK-12-Sys/
  ShAK-12-Sys.dll
  bundles.json
  bundles/shak12/*.bundle
  db/...
```

## Building

Requires the .NET 10 SDK and an SPT 5.0.0 runtime (for the server assemblies).

```
dotnet build -c Release -p:SptRuntime="C:\path\to\SPT_Runtime"
```

The build output under `bin/Release/ShAK-12-Sys/` is the mod folder.

## Notes

- Item registration runs at `OnLoadOrder.Preload`, before profiles are loaded; `CustomItemService` refuses new items once profiles are loaded.
- The item definitions are data-driven from the JSON files in `db/`. The overrides are sparse: SPT 5.0 tracks which `TemplateItemProperties` members were explicitly assigned and only copies those, so every other value is inherited from the cloned base item.
- The asset bundles (built for Unity 2019.4) have their external shader reference patched to the SPT 5.0.0 `p0/Reflective/Bumped Specular SMap` shader (`CAB-56d9…`, path ID `-7759032465914335435`). If EFT's Unity 6 runtime rejects the older bundle format, the items will still work but need their bundles rebuilt in Unity 6.

## License

MIT. See [LICENSE](LICENSE).

## Credits

* Original mod: **Avehulian**
* This is an original SPT 5.0.0 server mod.
