# Fast Pure Python 3 ROF — Multigrid, Bitpacking (SWAR) & 2D DP

Høyoptimalisert, krasjsikker og ren **Python 3 + NumPy**-implementasjon av **Rudin–Osher–Fatemi (ROF)** med 3-nivås multigrid, `uint64` bitpacking (SWAR), 2D dynamisk programmering (`cumsum` integralbilde), KLT-fargedekorrelasjon og parallell kjøring på 8 støytyper.

## Hva som gjør adaptive ekstra rask i ren Python 3
1. **3-nivås Multigrid (`4× → 2× → 1×`) + Batched `(C, H, W)` FISTA:** Kjører alle 3 fargekanalene samtidig i én sammenhengende `(3, H, W)`-array (3× mindre Python-overhead) og forhåndsdiffunderer lavfrekvente flater på `1/16` og `1/4` av pikslene.
2. **`uint64` Bitpacking (SWAR) for Salt & Pepper:** Pakker 64 piksler per `uint64`-ord med `np.packbits` og hopper over hele 64-pikslers blokker der `word == 0`, før sparsom $3\times 3 \to 5\times 5$ ikke-mettet median kun kjøres på aktive piksler.
3. **2D DP (`cumsum` integralbilde) $O(1)$ Guided Filter:** Konstant tid per piksel for krominans-polering og FFT-spektralbakgrunn.
4. **Automatisk BLAS-trådkontroll & full krasjsikring:** Håndterer `NaN`/`Inf`, 16-bit PNG/TIFF, RGBA, CMYK, EXIF-rotasjon, bittesmå bilder (`1×1`) og ensfargede bilder uten krasj.

## Filer
- `rof_fast.py` — Enkel frittstående modul og rask 640×360 RGB benchmark (`python rof_fast.py`).
- `rof_denoise.py` — Batched `(C, H, W)` peker-byttet FISTA + 3-nivås multigrid + auto-tuning.
- `rof_improved.py` — Batched Multigrid KLT-Bregman, `uint64` bitpacked impulsfilter, `rfft2` notch, Homomorfisk Log-ROF, Anscombe VST, $\mathrm{TGV}^2$, TV-$L^1$ og blind regime-detektor.
- `noise_models.py` — 8 støytyper med `NaN`/`Inf`-sikring.
- `parallel_runner.py` — Parallell motor (`ThreadPoolExecutor` / `ProcessPoolExecutor`) og krasjsikker bildelaster.
- `benchmark_levels.py` — 4-nivås benchmark (`0.05, 0.12, 0.22, 0.32`).
- `app_gui.py` — 3-faners GUI (*Bilder | Grafer | Fler-nivå*) med bildeopplasting.
- `test_rof.py` — **43 enhetstester** (matematikk, krasjsikring, bitpacking, multigrid og fler-nivå).

## Kjøring
```bash
# Rask benchmark (640x360 RGB):
python rof_fast.py

# Start GUI med bildeopplasting og 3 faner:
python app_gui.py

# Kjør alle 43 enhetstester:
python -m unittest test_rof.py -v
```

## Low noise
<img width="959" height="540" alt="image" src="https://github.com/user-attachments/assets/e8c5f0e6-127a-4b57-aac2-2362217c2341" />
<img width="959" height="533" alt="image" src="https://github.com/user-attachments/assets/f82ba38f-3a57-4d40-a1bd-74dfabbaa755" />
<img width="959" height="538" alt="image" src="https://github.com/user-attachments/assets/aabea774-0fc3-47f5-bbf0-10e9528fa8bb" />

<img width="956" height="536" alt="image" src="https://github.com/user-attachments/assets/e9aa1937-084d-416e-96e1-70a482cb3106" />
<img width="956" height="530" alt="image" src="https://github.com/user-attachments/assets/d35cc313-0260-4daf-b36b-38db424919e7" />
<img width="950" height="532" alt="image" src="https://github.com/user-attachments/assets/cd015025-fc77-43bb-9820-d2650e0221df" />

## High noise

<img width="959" height="518" alt="image" src="https://github.com/user-attachments/assets/29b5c988-c247-41b8-a0b4-465be8dcdb73" />
<img width="959" height="543" alt="image" src="https://github.com/user-attachments/assets/00854c0d-0ddf-4a73-b246-319f2ab19f4c" />
<img width="959" height="524" alt="image" src="https://github.com/user-attachments/assets/3a9627ff-83dd-43c5-990f-51045a0940e2" />

<img width="952" height="542" alt="image" src="https://github.com/user-attachments/assets/73c55424-270c-4127-93d1-e6ce07361ed3" />
<img width="959" height="528" alt="image" src="https://github.com/user-attachments/assets/9a2374b0-9e02-40d6-a873-4b6b679cab53" />
<img width="959" height="536" alt="image" src="https://github.com/user-attachments/assets/b5517fc3-fd0d-4822-afa8-1c9ef7c154aa" />
