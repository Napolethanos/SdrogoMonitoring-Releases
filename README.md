# SdrogoMonitoring — Releases

Repository ufficiale di distribuzione binaria e canale di auto-aggiornamento per **SdrogoMonitoring**, widget desktop nativo per Windows 10/11 (**x64** e **ARM64**).

## Download

Scarica l'ultima versione dalla pagina [**Releases**](https://github.com/Napolethanos/SdrogoMonitoring-Releases/releases/latest):

- **`SdrogoMonitoring-vX.Y.Z.exe`** — Windows 10 / 11 **x64** (Intel / AMD)
- **`SdrogoMonitoring-vX.Y.Z-arm64.exe`** — Windows 11 **ARM64** nativo (Qualcomm Snapdragon)
- **`SHA256SUMS.txt`** — Checksum SHA-256 ufficiali per la verifica dell'integrità

Ogni eseguibile è **portatile e self-contained** (singolo file `.exe`, zero dipendenze esterne).

## Funzionalità principali

- **Monitoraggio hardware live**: GPU (`%`, `°C`, VRAM, Watt, Hot Spot, Clock, Ventole), CPU (`%`, `°C`, Watt, Clock, VCore), RAM (`GB`, `%`, temperature banchi DIMM o riepilogo moduli WMI), SSD / Storage (lettere unità, spazio libero stile Esplora File, temperatura, salute SMART/NVMe, R/W live).
- **FPS & Frametime anti-cheat safe**: tracciamento nativo ETW (`DXGI`/`D3D9`/`DxgKrnl`) senza DLL injection, con `FPS live`, `Media`, `1% low`, `0.1% low` e grafici sparkline.
- **Top 5 Processi on-demand**: utilizzo GPU (WDDM 2.0+ e VRAM), CPU e RAM per processo o raggruppati per app.
- **Vista Super Compatta & Finestra Dettagli (`⚙`)**: interfaccia dark glassmorphism sempre in primo piano, gestita anche su setup multi-monitor e standby.
- **Auto-aggiornamento in-app**: controllo automatico delle release su questo repository con selezione automatica dell'architettura (`x64` / `ARM64`), verifica integrità SHA-256 e sostituzione automatica dell'eseguibile.

## Verifica integrità (PowerShell)

```powershell
Get-FileHash .\SdrogoMonitoring-v1.8.2.exe -Algorithm SHA256
```

Confronta l'hash ottenuto con quello riportato nel file `SHA256SUMS.txt` allegato alla release.
