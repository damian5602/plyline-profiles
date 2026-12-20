# Plyline Slicer – printer presets

Vendor preset packages for [Plyline Slicer](https://github.com/damian5602/plyline): printers,
filaments and print processes for 69 printer manufacturers plus the generic presets.

Plyline downloads these packages from the **releases** of this repository – you choose the
manufacturers you use in the app (setup wizard or *Preset manager › Manufacturers*) and only those
are installed and loaded. You never need to download anything from here by hand.

## Layout

```
profiles/<vendor>/
  _vendor.json        id, version, name, change notes
  printer_model/      printer models (shown in the printer picker)
  printer/            printer presets
  filament/           filament presets
  process/            print process presets
  cover/              printer model pictures
```

The preset format is described in the Plyline documentation (`docs/presets.md`).

## Releases

Each release (`profiles-YYYY.MM.DD`, …) carries:

- `<vendor>-<version>.zip` – one archive per vendor package,
- `profiles-index.json` – versions, SHA-256 checksums, sizes and change notes of all packages,
- `profiles-index.json.sig` – Ed25519 signature of the index.
- `printer-catalog.json` – printer models of every package (no pictures), so the setup wizard can
  list all manufacturers' printers before any package is downloaded; its checksum is in the signed
  index.

The app verifies the signature with the public keys built into it before reading the index, and
every archive against the checksum in the signed index, so a changed file on the download server is
rejected. Releases are built and signed by the maintainer with `plyline-cli presets bundle`; the
signing key never leaves the maintainer's computer.

## Where the presets come from

The vendor packages are generated with `plyline-cli presets build-library` from the vendor profiles
distributed with OrcaSlicer – see [NOTICE](NOTICE). Corrections are welcome as issues or pull
requests against `profiles/`; they are carried into the generator so the next regeneration keeps
them.

## License

GNU Affero General Public License v3.0 – see [LICENSE](LICENSE) and [NOTICE](NOTICE).
