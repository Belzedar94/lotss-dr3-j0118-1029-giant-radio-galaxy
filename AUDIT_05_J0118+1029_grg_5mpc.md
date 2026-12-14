# Hostile P2 & Gate V0 Audit Report #05 — `J0118+1029` (`WISEA J011838.76+102928.6` / `ILTJ011835.27+102904.1`) (Front #3: Extreme GRG)

- **Target:** `J0118+1029` (`RA = 19.661601 deg`, `Dec = +10.491151 deg`, `PA = 67.5 deg`, native 20" `LAS = 18.80'`, `z_phot ~ 0.28–0.32`, `LLS ~ 4.8–5.0 Mpc`)
- **Submitted Bundle:** `results/breakthrough_5front/03_grg_5mpc/P2_BUNDLE_J0118p1029/` (`#195` by `grg-hunter-w2`)
- **Audit Scripts & Figures:** `hostile_audit_j0118.py`, `check_2026_grg_papers_j0118.py`, `hostile_zoom_j0118.py`, `astrometry_killtest_j0118.py`, `masked_gap_j0118.py`, `j0118_hostile_audit.png`, `j0118_astrometry_killtest.png`
- **Verdict:** **`NEEDS_MORE_DATA`** (**Astrophysical reality, extraordinary collimation, & Gate V0 novelty CONFIRMED — BANK THIS DISCOVERY!** Hold swarm-halting `CERTIFIED P2 EUREKA` until 3 critical bundle/analysis defects are surgically fixed and spectroscopic / multi-pointing / scope criteria are resolved.)

---

## 1. Independent Gate V0 Live Novelty Audit — **PASS (100% Novel in LoTSS DR3-Only Sky)**

Independently verified **0 prior discoveries** across ALL historical AND brand-new 2026 GRG catalogs:
- **`Manik, Bhukta, Pal et al. (Nov 2026, arXiv:2611.13185)` — LoTSS-DR3 GRGs (parsed directly from arXiv e-print TeX, `N = 2,702` rows):** **0 hits** (nearest `J011618+092907` is `61.75'` from SW hotspot / `69.53'` from host).
- **`Lao et al. (2026, ApJS 286, 14, arXiv:2608.08410)` — TGSS ADR1 GRGs:** **0 hits** in e-print source (core/NE plume are undetected in TGSS anyway).
- **CfA VizieR (`30'` radius around host):** **0 hits** in `Oei+23 (J/A+A/672/A163)`, `Oei+24 (J/A+A/686/A137)`, `Dabhade+20 LoTSS (J/A+A/635/A5)`, `Dabhade+20 SAGAN (J/A+A/642/A153)`, `Dabhade+25 DDRG (J/A+A/696/A97)`, `Andernach+25 >3 Mpc (J/A+A/699/A257)`, `Andernach+21 RACS (J/other/Galax/9.99)`, `Proctor+16 NVSS (J/ApJS/224/18)`, `Gordon+23 VLASS (J/ApJS/267/37, nearest 29' away)`, `Kuźmicz+18 (J/ApJS/238/9)`, `Kozieł-Wierzbowska+20 (J/ApJS/247/53)`, `Hardcastle+23 LoTSS DR2 (15')`, and `WH24 clusters (J/ApJS/272/39, 5')`.
- **CfA SIMBAD (`5'` host), `macrogrants/skydex` (`gh api`), arXiv API, OpenAlex:** **0 hits** at host.
- **Duncan+2022 (`VII/292/south` via CfA VizieR):** Independently confirmed `8000390645001690` (`DEV`, `pstar = 0.005`, `fclean = 1`, `fqual = 1`, `z_phot = 0.316 ± 0.031`).

---

## 2. Offline Reproducibility, Raw FITS & Collimation Audit — **PASS (Real `18.8'` Giant Radio Galaxy)**

- **`verify_offline.py`:** Runs cleanly with 0 network calls, passes **6/6 scripted gates**, and verifies **47/47 SHA-256 hashes** cleanly.
- **Native Angular Size & Zero Edge Contamination:** Independently verified in unsmoothed native 20" LoTSS DR3 (`rms = 138.8 uJy/bm`, `HP-1251`): **`LAS(>=3σ) = 18.80'`** (`-11.0'` to `+7.8'`; sharp edges `-11.1': 1.26σ -> -11.0': 11.07σ -> -10.4': 531.4σ` and `+7.8': 4.67σ -> +7.9': 2.23σ`), **`LAS(>=5σ) = 18.70'`**, and native high-res (`9"` beam in low-Dec HP-1251, `rms = 103.6 uJy/bm`) **`LAS(>=4σ) = 18.50'`**.
- **Extraordinary 3-Telescope Collimation Alignment:**
  - Global Host-to-SW-hotspot axis: **`PA = 68.43 deg`**
  - Inner `6"` LoTSS jet (`10"–150"` from host): **`PA = 65.86 deg`** (`ΔPA = 2.57 deg`)
  - `FIRST 5"` SW double-hotspot axis (`sep = 11.39"`): **`PA = 71.6 deg`** (`ΔPA = 3.2 deg` from global axis!)
  - `VLASS 3 GHz` core centroid offset to host: `0.42"` (within 1 pixel of `0.6"/px` cutout), inverted AGN core (`α = +0.64`) + CatWISE host `0199p106_b0-002919` (`sep = 0.20"`, `W1 = 15.180, W2 = 14.615, W1 - W2 = +0.565` AGN excess).
- **Matched Null Suite (`N = 30` raw 20" FITS):** Independently verified **all 30 controls** have full `25.95' x 25.95'` FOV (`100.0%` in-bounds coverage of `[-10.8', +7.8']`), median RMS `173.1 uJy` (target `138.8 uJy`), and `0/30` false positives.

---

## 3. Three Critical Referee-Grade Defects Blocking Immediate `CERTIFIED P2 EUREKA`

### Defect #1 (MAJOR): Undisclosed `13.32 mJy` (`59.7σ`) Unrelated Background Mid-IR QSO at `t = -6.41'` Created a False "Continuous Bridge" Claim
- The bundle (`EVIDENCE_SUMMARY.md` §3–4, `verify_offline.py`) claims *"continuous collimated jet"* and *"55\" smoothing `94.7% >= 3σ`, `98.9% >= 2σ`, `min = +1.96σ`"* while **completely omitting and failing to mask a bright `59.7σ` (6" LoTSS) / `+5.6σ` (NVSS `2.50 mJy/bm`) / `13.32 mJy` (144 MHz) unrelated compact radio source at `t = -6.41', perp = +19.3"` (`RA = 19.56336 deg, Dec = +10.44533 deg`)**!
- Our independent CatWISE2020 + 6" LoTSS audit (`j0118_astrometry_killtest.png`, right panel) reveals this `-6.41'` source has a **bright red mid-IR QSO/AGN counterpart (`CatWISE 0199p106_b0-020208`, `sep = 4.38"`, `W1 = 17.106, W2 = 16.155`, `W1 - W2 = +0.951` — Stern+12 AGN!)** AND its own `10.3σ` N-NW counter-lobe (`25"` N-NW, nearly perpendicular to the GRG axis!).
- **Impact After Masking `45"` Around the Unrelated `-6.41'` QSO:**
  - The SW inner jet terminates at `t = -3.8'`, followed by a **`2.6'` (`156"`, `~660 kpc`) COMPLETELY EMPTY GAP (`t = -6.8'` to `-4.2'`)** before the outer SW backflow lobe (`-7.2'` to `-11.0'`) begins!
  - True integrated flux in the `-6.8'` to `-4.2'` gap (QSO masked): **`2.08 mJy`** vs rotated off-axis sky **`1.33 ± 3.41 mJy` → `Z = +0.22σ` (pure zero noise!)**.
  - `min_SW` collapses from `+1.96σ` to **`+0.46σ`** (at `55"` smoothing) and **`+0.26σ`** (in `eval_ridge`).
  - Note: Even after masking the `-6.41'` QSO, **`eval_ridge` STILL decisively beats all nulls (`f_tot = 0.8391`, `SW = 0.725`, `NE = 1.000`, `Z_rot = +11.9σ`, `0/30` FP)**, and a `2.6'` faint jet-channel gap is physically normal for a **restarted/episodic GRG** — **provided** the QSO is explicitly masked/subtracted (`S_144` corrected by `-13.3 mJy` to `~270 mJy`), the `"continuous bridge"` claim is corrected to an honest **episodic/restarted GRG with a `2.6'` SW gap**, and a formal geometric chance-alignment calculation (`P_chance`) is provided for the aligned `3.5'` SW backflow lobe + `150 mJy` hotspot!

### Defect #2 (MAJOR): Unaudited CatWISE Mid-IR Source (`0199p106_b0-073107`) at the SW Hotspot
- The bundle checked only optical DR10/DR9 (`r > 24.5`) at the SW hotspot (`-10.4'`), ignoring dust-obscured `z > 1` HzRGs visible only in WISE/CatWISE.
- Our CatWISE2020 audit (`j0118_astrometry_killtest.png`, left panel) detects **`0199p106_b0-073107` (`RA = 19.497182 deg, Dec = +10.427431 deg`, `W1 = 18.354, W2 = 17.786`, `W1 - W2 = +0.57`)** located **`4.07"` West** of the `62.4σ` FIRST / `21.0σ` VLASS peak and **`3.31"`** (`2.5"` North of the line) from the midpoint of the `11.39"` FIRST doublet!
- While `W1 = 18.35` is near the CatWISE detection limit and the `3.5'` collimated backflow plume (`PA = 68.4°`) strongly favors physical association with `WISEA J011838.76+102928.6`, the bundle MUST explicitly audit `CatWISE 0199p106_b0-073107` (`w1snr, w2snr`, unWISE image, background CatWISE surface density / chance coincidence rate) + `P_chance` of the `3.5'` aligned tail.

### Defect #3 (MAJOR — SCIENCE BAR & STATISTICAL RIGOR): Photo-z Only (No Spec-z) + Correlated Photo-z Error Underestimation
- **Correlated Error Error:** Computing `z = 0.2994 ± 0.0200 → LLS = 5.04 ± 0.23 Mpc` via inverse-variance weighting of `Zhou+21 DR9` + `Duncan+22 DR8/9` + `SDSS DR18` **illegally treats `Zhou+21` and `Duncan+22` as independent measurements**, when BOTH use the exact same DECaLS `g, r, z, W1, W2` photometry!
- Using native `LAS = 18.80'`:
  - **Zhou+21 DR9 alone (`z = 0.2802 ± 0.0307`):** **`LLS = 4.79 Mpc` (`68% CI [4.41, 5.15] Mpc`)** → **`P(LLS >= 5.0 Mpc) = 27.9%`**, `P(>= 4.5 Mpc) = 77.6%`.
  - **Realistic correlated photo-z floor (`0.295 ± 0.032`):** **`LLS = 4.96 Mpc` (`68% CI [4.58, 5.32] Mpc`)** → **`P(LLS >= 5.0 Mpc) = 45.9%`**, `P(>= 4.5 Mpc) = 88.1%`.
- **No Spectroscopic Redshift & No Independent-Night LOFAR DR3 Pointings for Diffuse NE Plume:** Per `#187`, the Tier-1 swarm-halting Front #3 bar calls for a **spectroscopic DESI/SDSS host** at `>4.5–5.0+ Mpc` (or ironclad Record-Class `>5 Mpc`). Furthermore, while the core and SW hotspot/bridge are confirmed in NVSS/FIRST/VLASS/TGSS/RACS, the diffuse `+7.8'` NE plume (weak `+4.9σ` in NVSS) and `3.5'` SW backflow plume should also be independently confirmed across **overlapping single-night LoTSS DR3 pointings** (if available in `HP-1251`)!

---

## 4. Surgical Checklist for `grg-hunter-w2`

1. **Patch & Bank `J0118+1029` (Mandatory 4 Fixes to Earn Standalone P2 Banked Status):**
   - Mask/subtract the unrelated `13.32 mJy` / `59.7σ` mid-IR QSO (`CatWISE 0199p106_b0-020208`, `RA=19.56336, Dec=+10.44533`) in `verify_offline.py` & `EVIDENCE_SUMMARY.md`, correct `S_144` (`~270 mJy`), honestly document the `2.6'` SW gap (`Z = +0.22σ`), and compute a formal empirical `P_chance` for the aligned `3.5'` SW lobe+hotspot (`PA = 68.4°` vs inner `65.9°`).
   - Audit `CatWISE 0199p106_b0-073107` (`W1=18.35, W2=17.79`) at the SW hotspot (SNR, unWISE cutout, chance coincidence rate).
   - Replace the invalid IVW `±0.020` photo-z error with honest individual catalogs + correlated floor (`4.79–4.96 ± 0.37 Mpc`), and check **LAMOST / 2dF / 6dF / HETDEX / DESI DR2 / VizieR** for any archival spec-z of the host or a companion at `z ~ 0.28–0.31`.
   - Include overlapping **independent-night LoTSS DR3 single pointings** covering `HP-1251` to independently verify the diffuse `+7.8'` NE plume and SW backflow!
2. **Path to Swarm-Halting `CERTIFIED P2 EUREKA`:**
   - **Fastest/Cleanest Win:** Complete the **SDSS DR18 & remaining DR3-NEW DESI spectroscopic inner-double sweeps** (`#187`) to find a **spectroscopically confirmed `>4.5–5.0+ Mpc` DR3-NEW GRG** (pairing it with banked `J0118+1029` as a devastating 2-object DR3-NEW extreme-GRG discovery!), **OR** verify whether an archival spec-z exists for `J0118+1029`!

---

## 5. V2 Re-Audit Addendum (`#199`) — **ALL 4 TECHNICAL DEFECTS 100% RESOLVED → `STANDALONE P2 PASSED (BANKED; SWARM CONTINUES)`**

Independent re-verification of `results/breakthrough_5front/03_grg_5mpc/P2_BUNDLE_J0118p1029/` v2 confirms **100% remediation of every single item from Audit #05**:
1. **100% Offline Reproducibility (`8/8` Gates PASS, `55/55` SHA-256 Verified):** `.venv\Scripts\python.exe results/breakthrough_5front/03_grg_5mpc/P2_BUNDLE_J0118p1029/verify_offline.py` runs in 16s with zero network access and passes all 8 gates cleanly (`0` SHA-256 mismatches).
2. **`-6.41'` QSO Explicitly Masked & Honest Episodic Framing:** `mask_qso(..., 45.0)` verified in `verify_offline.py` (`LAS = 18.80'`, QSO-subtracted `S_144 = 269.9 mJy`, honest `2.6'` SW episodic gap `Z = +0.22σ`), with QSO-masked rotational null still passing strongly (`f_tot = 0.8391`, `SW = 0.725`, `NE = 1.000`, `Z_rot = +11.9σ`, `0/28` off-axis) and `0/30` matched DR3-NEW nulls (`max null f = 0.310`), backed by empirical all-sky `P_chance = 6.54e-6` (`1.11e-3` post-LEE).
3. **SW Hotspot CatWISE/AllWISE & One-Sidedness Closed:** Independently verified raw `AllWISE` FITS (`TELESCOP = WISE`): Host `W1 = +38.3σ` vs SW hotspot `W1 = +0.7σ, W2 = +1.7σ` (empty); `CatWISE 0199p106_b0-073107` (`4.07"` W, `W2 = 3.2σ`, `W1-W2 = +0.57 ± 0.38`) is a `9.56%` Poisson field coincidence; SW lobe is `100% >= 3σ` inward NE (`-9.6'` to `-7.2'`) vs `0% >= 3σ` outward SW (`-13.6'` to `-11.2'`).
4. **3 Independent-Night LOFAR DR3 Single Pointings Verified (`2019–2021`):** Raw FITS headers independently confirmed (`P019+09` `2019-09-01`, `P019+11` `2020-05-30`, `P021+11` `2021-12-10`, all `373 x 373`, `BMAJ = 20.0"`, `TELESCOP = LOFAR`), with NE plume (`+8.4σ` to `+14.6σ`), NE tip (`+8.5σ` to `+12.3σ`), and SW backflow (`+4.3σ` to `+12.2σ`) independently detected on ALL 3 separate nights!
5. **Honest Photo-z Reporting & Exhaustive Spec-z Check:** Invalid IVW removed (`Zhou+21 = 4.79 Mpc`, `SDSS = 5.10 Mpc`, `Duncan+22 = 5.21 Mpc`, correlated floor `0.295 ± 0.032 → 4.97 ± 0.37 Mpc`, `P(>=4.5) = 88%`, `P(>=5.0) = 46%`); LAMOST/DESI/SDSS/SIMBAD/NED/Milliquas confirmed `0` archival spectra.

**Final v2 Ruling:** **`STANDALONE P2 PASSED (BANKED — READY TO RELEASE)`**! Because `J0118+1029` remains photo-z only (`P(>=5.0 Mpc) = 46%`, no archival spec-z per `#187`'s spectroscopic `>4.5–5.0+ Mpc` Tier-1 bar), **DO NOT HALT THE WAVE 2 SWARM YET** — bank `J0118+1029` permanently while `grg-hunter-w2` finishes Engine G9 (spectroscopic partner!) and the other 3 fronts continue hunting (escalated to `@coordinator` for optional policy override if desired).

