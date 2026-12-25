# HLT diphoton trigger efficiency — 2023 results

Tag-and-probe measurements of the CMS diphoton HLT leg efficiencies on 2023 data. Companion to
[HLT-diphoton-efficiency-2024-results](https://github.com/santanumahata/HLT-diphoton-efficiency-2024-results).

## ▶ Interactive comparison tool

Overlay and compare any **2023 and 2024** curves on one plot (drag or click to add; built-in
glossary decodes every label):
**https://santanumahata.github.io/HLT-diphoton-efficiency-2024-results/**

## Current results (25 December 2026)

`csvs/`, `efficiency_plots/`, `fit_plots/` and `jsons/` hold this run, for preBPix and postBPix. `fullPath/` is from an
earlier production and was not redone.

**What is new**
- **pT bins start at 18 GeV for both legs.** The seeded leg is measured through its 30 GeV turn-on:
  18, 25, 28, 30, 32, 35, 37, 40, 45, 50, 60, 70, 90, ∞. Unseeded: 18, 21, 25, 28, 31, 35, 40, 45, 50, 60, 70, 90, ∞.
- **New fit settings.** Each fit starts above the mass where the pT cuts remove events (2·√(35·pT) GeV), parameters stuck
  at a limit are frozen in a second fit, and the failing fit takes its tail shape from the passing fit.
- **Yield errors** are the plain fit errors times √(Σw²/Σw). The `SumW2Error` option used in tests was unstable.

**Where each value comes from** (column `method`)
- `fit` (184 of 250 bins): both fits converged with an accurate error matrix, possible errors and a free Z peak, and
  there are at least 50 passing signal events.
- `cut-and-count` (66 bins): every other bin, and always the seeded leg below 28 GeV. Signal region 80–100 GeV,
  background from 60–80 and 100–120 GeV.

**What the uncertainty contains**
- Fit bins: fit error ⊕ |eff(CMS shape) − eff(Exponential)|.
- Cut-and-count bins: statistical error only.
- **Not included:** the difference between fit and cut-and-count. It is larger than the quoted uncertainty in 45 of
  the 184 fit bins, so the uncertainty can be too small there. Both values are in the CSV.

**CSV columns:** use `efficiency`, `total_unc_hi` and `total_unc_lo`. `eff_cms`, `eff_exp` and `eff_count` are the single
methods, for comparison.

**TriggerSF JSONs:** nominal, up and down in |η_SC| × R9 × pT. The seeded leg is 0 below 18 GeV. Barrel R9 < 0.50 and
endcap R9 < 0.90 are not measured and take the nearest category; |η_SC| > 3 is 1.

**Fit pictures:** the errors printed on them do not include the event-weight factor √(Σw²/Σw); the CSV and JSONs do.

## What the labels mean

**Two data-taking eras** (2023 is split at the BPix pixel-detector boundary):
- `preBPix` — the earlier 2023 era.
- `postBPix` — the later 2023 era.

**Two trigger selections:**
- **standard** — the top-level `csvs/`, `efficiency_plots/`, `fit_plots/`, `jsons/`; the
  track-isolation selection.
- **fullPath** — everything under `fullPath/`; adds the full HLT-path requirement on top of the
  standard selection.

**Legs:** `seed` = seeded (lead) leg; `unseed` = unseeded (sublead) leg (requires the tag to have
fired the seeded leg).

**ECAL region / shower shape:** `EB` = barrel (|η| < 1.44), `EE` = endcap (1.57 < |η| < 2.5).
`R9` = E₃ₓ₃ / E_RAW (shower containment). Categories: EB R9 0.50–0.55 / 0.55–0.85 / > 0.85;
EE R9 0.90–0.93 / > 0.93.

**Fit model:** signal = Breit–Wigner ⊗ double-sided Crystal Ball; background = RooCMSShape
(nominal, `bwDscbCms`) or Exponential (alternate, `bwDscbExp`). Fit efficiency = fitted pass fraction.

## Layout

- `csvs/hlt_2023_trigger_efficiency_asym_errors.csv` — consolidated efficiencies + asymmetric
  uncertainties (standard selection).
- `efficiency_plots/` — efficiency vs probe pT, one plot per (era, leg), all pT bins at their upper edge (categories shifted
  by up to 0.6 GeV for visibility); open markers are cut-and-count.
- `fit_plots/{preBPix,postBPix}/…` — the individual tag-and-probe mass-fit plots.
- `jsons/2023{preBPix,postBPix}/TriggerSF_*.json` — HiggsDNA `TriggerSF` correctionlib JSONs
  (SCEta × r9 × pt multibinning, nominal / up / down; lead ↔ seed, sublead ↔ unseed).
- `fullPath/` — the same four subtrees for the fullPath selection.

## Correspondence to the 2024 repo

The 2024 repo uses labels `etaR9rw_{noPresel,withPresel}[_fullPath]`. The `_fullPath` suffix there
means the **same** full-HLT-path requirement as this repo's `fullPath/` subtree. The differing axis:
2023 splits on data-taking era (preBPix / postBPix), whereas 2024 splits on how the η–R9 reweighting
was derived (noPresel / withPresel).

## Earlier production (2026-11-25, replaced): Cone-based H/E preselection fix (`probe_hoe_bc < 0.08`)

The standard selection (`csvs/`, `efficiency_plots/`, `fit_plots/`, and `jsons/`) has been updated
after fixing the MiniAOD TnP ntuplizer H/E branch swap: switching the offline probe cut from
single-tower `probe_hoe < 0.08` (`hadTowOverEm()`) to cone-based `probe_hoe_bc < 0.08`
(`hadronicOverEm()`, matching both Run 3 NanoAOD `Photon_hoe` and online HLT
`EgammaHLTHcalVarProducerFromRecHit`, `useSingleTower=False, outerCone=0.14`).

- **Fitter:** Re-run with the latest `cms-egamma/egm_tnp_analysis` (`CMSSW_11_2_0`) + custom
  `BW×DSCB` and asymmetric Minos error patches (cross-checked against `CMSSW_10_6_8` to
  `median |Δ| = 0.015 pp`; 5 bins where `CMSSW_11_2_0` hit HESSE status `-1` use the matching
  converged `CMSSW_10_6_8` fit and plot).
- **Uncertainties & binning:** All pT bins (including `[0, 35]` seeded and `[0, 21]` unseeded)
  are plotted at each bin's right edge in `efficiency_plots/` (overflow `[90, ∞)` capped at 120 GeV),
  with total uncertainty `stat (Minos fit) ⊕ |eff_CMS − eff_Exp|` strictly capped at `[0, 1.0]`.
- **JSON R9 boundary fix:** Sublead (`unseed`) `TriggerSF` JSON `r9` edges are now corrected from
  `[0.0, 0.56, 0.85, 0.90, 999.0]` to `[0.0, 0.55, 0.85, 0.93, 999.0]` to match the fitter bins.
- **Note:** `fullPath/` remains from the previous production and has not been re-run yet.

## Earlier production (2026-11-26, replaced): Full AN-24-116 preselection alignment (`opt2_20261125`)

All 20 standard 2023 categories (`preBPix` & `postBPix` × `{seeded, unseeded}` × 5 η–R9 bins) were
re-run natively in the latest `CMSSW_11_2_0` `egm_tnp_analysis` framework (`BW×DSCB + Minos`,
**100% native convergence, 0 `CMSSW_10_6_8` fallbacks**) with the full preselection alignment:

- Cone-based H/E (`probe_hoe_bc < 0.08`)
- AN-24-116 inverted pixel veto on probes (`probe_hasPixelSeed == 1`, removing 10–14% low-pT
  non-electron/FSR fakes and lifting 21–25 GeV unseeded EB efficiency by `+0.42` to `+0.89 pp`)
- NanoAOD-exact quadratic charged isolation in the MiniAOD OR (`probe_pfRelIso03_chg_quad`,
  CMSSW `RunIII_Winter22` formula, `0` `-99` entries)
- EGamma S&S `Scale` re-evaluated using `probe_full5x5_r9`
- Max plateau `|eff_CMS − eff_Exp|` drops to `1.40%` (`preBPix`) / `1.83%` (`postBPix`); all 4
  `TriggerSF` JSONs validated with `correctionlib`.
