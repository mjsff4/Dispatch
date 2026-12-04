# Context (TCFD Dispatch, branch tcfd)

**Current Task**: TCFD Dispatch for Windows: build 4 installed and working on the laptop; next are the installer clean-up, a backup map, the call pop-up and the Property box.

**Key Decisions**
- Windows build in GitHub Actions: web export on Linux, electron-builder on Windows; release `TCFD-Dispatch-Setup.exe`, API api.resgrid.com, Mapbox key from the `TCFD_MAPBOX_PUBKEY` secret.
- Property box reuses the AVL map's live county lookup (LaSalle GIS TaxParcels/MapServer/0, then Lasalle_IL_PAT_Report/MapServer/0); business names from Resgrid POIs inside the parcel.
- TM4 data stays local (never in Resgrid or GitHub).

**Next Steps**
- Installer: close a running copy itself (customCheckAppRunning), pack only what electron/ needs (push receiver), `--publish never`, description/author.
- Backup map with the AVL map's free maps (OSM, Esri/USGS imagery, USGS topo) when Mapbox is unavailable.
- Call pop-up (local ring listener + test-ring script) and the Property box on New Call.
