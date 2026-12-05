# Reproducing the ISM Power Supply

The source baseline is [monorepo revision 1e7f6c93](https://github.com/squirelworks/international-squirrel-machines/tree/1e7f6c93bb9fa88a6060b67d5cb8532861da5914/power-supply). The standalone tree keeps `kicad/`, `fab/`, `firmware/`, `shell/`, and the device-owned `scripts/build_power_supply.py` at the repository root.

Shared helpers and the KiCad library are pinned checkouts:

- `ism-kicad-library` @ `03ef1296e7b5082cb1ba091fed146666599f1cbb` → `common/` (CI also stages `.deps/library` and a relative `.deps/common` → `library` symlink)
- `ism-hardware-build-tools` @ `c3c0c61636a2f96c0ee50e68ff98bfe933381b8f` → `scripts/` (overlay `build_power_supply.py` back onto that tree)
- `ism-cad-verifier` @ `69b12c03051669784ef25d67d9bab177906ffdce` → `tools/` (for `cad-verify` / device-projects CI)

Generate locally (with `common/` and `scripts/` staged as above, inside a KiCad 8 environment):

```bash
python3 scripts/build_power_supply.py
```
