# Exploiting Symmetry in Quantum Reservoir Computing

[![IEEE QAI 2026 Best Paper Award](https://img.shields.io/badge/IEEE%20QAI%202026-Best%20Paper%20Award%20%231-C9A227)](#news)
[![arXiv](https://img.shields.io/badge/arXiv-2607.01187-B31B1B)](https://arxiv.org/abs/2607.01187)
[![Talk video](https://img.shields.io/badge/talk-video%2012%3A48-2E7D32)](#conference-talk)
[![Reproduction checks](https://github.com/eybmits/qrc-symmetry/actions/workflows/validate.yml/badge.svg)](https://github.com/eybmits/qrc-symmetry/actions/workflows/validate.yml)
[![Python 3.13](https://img.shields.io/badge/python-3.13-3776AB)](requirements.txt)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

> 🏆 **Best Paper Award at IEEE QAI 2026: ranked #1 of all papers.**
> ([See the certificate](#news))

**Markus Baumann, Michael Poppel, Thomas Gabor, Maximilian Zorn, Claudia Linnhoff-Popien, Jonas Stein**<br>
QAR-Lab, LMU Munich · University of Exeter

**[Paper (arXiv)](https://arxiv.org/abs/2607.01187)** ·
**[Talk video](#conference-talk)** ·
[Six-page PDF](paper/qai2026/main_6page.pdf) ·
[Extended PDF](paper/qai2026/main.pdf) ·
[Reproduction guide](experiments/paper_experiments/REPRODUCE.md)

Quantum reservoir computing trains only a simple readout on measured values. This
work shows how to keep a symmetry of the data intact all the way to that readout,
so that a quantum reservoir learns **one shared forecasting rule from all sensors
at once**. The repository holds everything needed to check the paper: code, saved
results, archived IBM hardware runs, and the paper sources.

## News

- **15 December 2026:** The paper won the **Best Paper Award** of the 2nd IEEE
  International Conference on Quantum Artificial Intelligence
  ([IEEE QAI 2026](https://attend.ieee.org/qai-2026/), Nottingham), ranked #1 of all
  papers at the conference.
- **December 2026:** The conference talk is available as a video; see
  [Conference talk](#conference-talk).

<p align="center">
  <a href="assets/best-paper-award-certificate.jpg">
    <img src="assets/best-paper-award-certificate.jpg" width="560"
         alt="Certificate: The Best Paper Award of the 2nd IEEE International Conference on Quantum Artificial Intelligence (QAI'26, Nottingham) is proudly presented to Markus Baumann, Michael Poppel, Thomas Gabor, Maximilian Zorn, Claudia Linnhoff-Popien and Jonas Stein in recognition of their paper Exploiting Symmetry in Quantum Reservoir Computing. Signed by Dr Amir Pourabdollah, General Chair, 15 December 2026.">
  </a>
</p>
<p align="center"><em>Best Paper Award certificate, IEEE QAI 2026, Nottingham, 15 December 2026.</em></p>

## At a glance

- **The problem.** In quantum reservoir computing (QRC), the quantum part is fixed
  and only a linear readout is trained. That readout never sees the quantum state,
  only the measured numbers. A symmetry of the data can therefore be present in
  the quantum state and still be lost at the measurement step.
- **The fix.** Let every sensor measure the same observables, shifted to its own
  position (*observable-orbit completion*), and train one shared readout. With a
  shared encoding and a ring-symmetric reservoir, the model is provably
  **shift-equivariant**: shift the input around the ring, and the forecast shifts
  in the same way.
- **The result.** On three simulated systems, the fully symmetric model's forecast
  error is **40.1% lower** on average than that of a fully untied baseline, with
  gains in all nine settings. The effect persists under noise, on **IBM quantum
  hardware (+31.8%)**, and on **real weather data (+5.6%, rising to +11.4% with
  the least training data)**.

<p align="center">
  <img src="assets/measurement-interface.png" width="760"
       alt="A quantum reservoir on the left encodes the inputs, evolves them with a fixed circuit and measures them; a trained readout on the right combines the measured numbers into a forecast. A dashed line between them is labelled: only numbers cross this line.">
</p>
<p align="center"><em>The trained readout sees only the measured numbers. Any structure in the
quantum state is useful only if it survives this line.</em></p>

## Why it matters

- **It pinpoints a blind spot that is specific to QRC.** A classical reservoir's
  readout can inspect the whole reservoir state; a quantum readout sees only the
  observables chosen for measurement. Checking the symmetry of the quantum state is
  therefore not enough. The paper separates the two ways the symmetry gets lost:
  shifted copies of an informative observable are never measured, or they are
  measured but attached to the wrong sensors.
- **It gives a simple recipe with a guarantee.** Measuring each observable together
  with all its shifted copies, and sharing one readout, makes the whole model
  shift-equivariant (Lemma 1 and Proposition 1 in the paper). The measured list
  grows only linearly with the number of sensors; how cheaply such orbits can be
  measured on a given device remains open.
- **It makes scarce data go further.** A shared rule learns from every sensor at
  once: with 8 sensors, 100 time steps give the shared readout 800 training
  examples instead of 100 per sensor. On real weather data, the benefit grows from +2.8% with 80 training
  steps to +11.4% with 10.
- **It holds beyond one simulation.** The comparison is repeated in a noisy
  dissipative reservoir, on IBM hardware, and on ERA5 weather data. Matched
  controls show that how the measurements are organized matters, not only how
  many there are.
- **The lesson transfers.** Design the quantum state, the measurements, and the
  classical learner together, so that the structure the physics provides is still
  there where the learning happens.

What is new is the diagnosis of these two failure modes at the
measurement/readout interface, an architecture whose four stages can be switched
on and off independently, and matched validation across simulation, hardware, and
real weather data. Observable-orbit completion itself is, in spirit, a standard
group-orbit construction.

## How it works

<p align="center">
  <img src="assets/four-stages.png" width="760"
       alt="Two four-sensor models side by side, one row per stage. Left, the symmetry is broken: a separate encoding f1 to f4, irregular reservoir couplings, scrambled observables, and separate readouts w1 to w4. Right, the symmetry is kept: one encoding f, equal ring couplings, the same observables at every sensor, and one shared readout w.">
</p>

The model forecasts a field on a ring of sensors, such as weather stations around
a circle of latitude, one step ahead. Each sensor is one qubit, encoded from its
own value and its two neighbors on each side. A fixed random two-layer circuit
acts as the reservoir, and only a ridge-regression readout is trained. The four
stages where the ring symmetry can be kept or broken become on/off switches:

| Switch | On: keeps the symmetry | Off: breaks it |
|---|---|---|
| **E** encoding | One patch-to-angle rule at every sensor | A separate rule per sensor |
| **H** reservoir | Local fields and couplings tied around the ring | Position-specific parameters |
| **O** observables | Every sensor measures the same observables, shifted to its position | The same channels, assigned to sensors in a fixed scrambled order |
| **R** readout | One shared readout for all sensors | A separate readout per sensor |

`1111` is the fully symmetric model and `0000` the fully untied baseline. All 16
combinations measure the same 61 features per sensor (a bias plus 60 Pauli
expectation values), so none of them wins by measuring more.

## Key results

<p align="center">
  <img src="assets/stages-combined-result.png" width="760"
       alt="Four cards from left to right: 0000, non-symmetric, 0; 0001, shared readout, +3.8%; 1011, plus encoding and observables, +14.4%; 1111, fully symmetric, +40.1%.">
</p>
<p align="center"><em>The stages help mainly in combination: one switch alone does little,
and all four together give by far the largest gain.</em></p>

*Relative improvement* is how much lower the test error (NRMSE) is than the
baseline's, in percent, averaged over paired reservoir seeds.

| Experiment | Comparison | Relative improvement |
|---|---|---|
| Digital audit: advection, Lorenz-96, and Kuramoto–Sivashinsky; 8, 10, and 12 sensors; 100 seeds each | `1111` vs `0000` | **+40.1%** on average; better in all 9 settings; `1111` ranks first of all 16 configurations |
| One switch at a time | E, H, O, or R alone vs `0000` | −0.4%, −0.4%, +0.6%, +3.8%; best three-switch model (E+O+R) +14.4% |
| Equal measurement budget | Aligned vs matched random measurements, 4 to 61 features per sensor | Aligned is robustly better in all 45 combinations of task, ring size, and budget |
| Noisy dissipative reservoir | Aligned vs scrambled measurement assignment, across dephasing and shot noise | +4.4% to +30.0%; robustly positive in all 81 task–noise combinations at 400 training steps |
| IBM quantum hardware: advection, 8 sensors, 10 seeds, 256 shots | The same raw counts, with measured values assigned to sensors correctly vs scrambled | **+31.8%** (NRMSE 0.084 → 0.057; 95% CI +22.1% to +41.9%); all 10 seeds improve |
| Real weather: WeatherBench 2 / ERA5 500 hPa height, 5 latitude rings × 8 sensors | `1111` vs `0000` | **+5.6%** on average; +11.4% with 10 training steps |

**Could a bigger readout or more data do the same?** Not as well:

- A dense readout that sees all K × 61 channels at once reaches +11.9%, against
  +39.8% for the aligned model under the same refit.
- Training the untied model on every rotated copy of the data reaches +37.9%, but
  needs one reservoir evaluation per rotation and stays 5 to 10 points behind the
  aligned model on every Lorenz-96 setting.
- Mixing the measured values by an orthogonal recombination keeps all the
  information but cuts the shared-readout gain from +39.8% to +2.3%. What matters
  is how the features are organized.

**Scope.** These are comparisons within the tested QRC designs; they do not show a
quantum advantage or a general weather-forecasting advantage. The 40.1%, 31.8%,
and 5.6% come from different experiments and baselines and are not one common
effect size. The 40.1% compares against a deliberately extreme baseline in which
nothing is shared; the matched controls above show the practical relevance. The
symmetry is known in advance, forecasts are one step ahead, and the hardware run
is small. Weather confidence intervals resample reservoir seeds on a fixed 2015
data window, not years or climates; the conservative weather subset has a
separate +3.621% result.

## Conference talk

<a href="https://github.com/eybmits/qrc-symmetry/releases/tag/qai2026-best-paper">
  <img src="assets/talk-thumbnail.png" width="560"
       alt="Conference talk: Symmetry as the right inductive bias for quantum reservoirs">
</a>

The 13-minute talk explains the idea from scratch: what a symmetry in data is,
where quantum reservoir computing can lose it at the measurement step, and how
much keeping it helps. It is published in the
[IEEE QAI 2026 release](https://github.com/eybmits/qrc-symmetry/releases/tag/qai2026-best-paper)
([download the video](https://github.com/eybmits/qrc-symmetry/releases/download/qai2026-best-paper/Exploiting_Symmetry_in_QRC_IEEE_QAI_2026_talk.mp4),
12:48, 4K, with English captions). The narration uses a synthetic voice, as the
video's end card states.

## Quick start

You can check the saved results and run one small paper experiment on your own
computer. This needs Python 3.13 and the packages below. It does not need a
quantum computer, an IBM account, a weather-data download, or LaTeX.

```bash
git clone https://github.com/eybmits/qrc-symmetry.git
cd qrc-symmetry
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/check_reproduction.py
```

On Windows, activate with `.venv\Scripts\activate` in Command Prompt. The Python
commands also work in a Conda environment; see [environment.yml](environment.yml).
The shell helpers for the large experiment sweeps need Bash (for example, WSL).

The check recomputes the 16-row factorial summary, the paper table, the IBM
10-seed statistics, and the WeatherBench confidence intervals from saved data.
It then simulates Advection K=8, seed 0, with the paper's 100/80/160
train/validation/test split and compares all 16 configurations with the saved
paper rows. Success ends with `Reproduction checks passed`. Allow a few minutes;
this is a regression check of one paper seed, not the complete experimental sweep.
Use `--cached-only` to skip the simulation. Both modes leave the checked results
unchanged.

## Reproduce the paper

| Goal | Command from the repository root | What it does |
|---|---|---|
| Check numbers and run one paper seed | `python scripts/check_reproduction.py` | Recompute saved summaries and check one exact paper experiment. |
| Check the archive and PDFs | `python scripts/validate_handoff.py` | Verify hashes, result anchors, source syntax, PDF metadata, and 6/8-page counts. Requires Poppler. |
| Rebuild all four paper PDFs | `python reproduce_all.py` | Regenerate the table and compile the paper using the saved figure PDFs. Requires LaTeX and `latexmk`. |
| Regenerate Figs. 2–5 and all paper PDFs | `python reproduce_all.py --figures` | Also run the plotting scripts and the Fig. 2 simulation. |
| Regenerate Figs. 2–5 without paper compilation | `python reproduce_all.py --figures --no-pdf` | Create plots and the table; no manuscript LaTeX build. |
| Rerun the complete experiments | See [REPRODUCE.md](experiments/paper_experiments/REPRODUCE.md) | Larger simulations; weather input and live hardware have separate requirements. |

The PDF and figure rebuild commands overwrite their generated files. Use a
separate clone if you want to compare with the original release. Generated PDF
bytes may vary with fonts, plotting libraries, LaTeX versions, and timestamps.
The checksum ledger records the **shipped artifacts**, not a promise that every
rebuild produces identical PDF bytes. Do not refresh it just to hide a mismatch.

<details>
<summary><strong>Installing LaTeX and Poppler</strong></summary>

For Ubuntu/Debian, the paper and PDF-check tools can be installed with:

```bash
sudo apt-get install latexmk poppler-utils texlive-fonts-recommended \
  texlive-latex-extra texlive-pictures texlive-publishers
```

On macOS, use a full TeX distribution such as MacTeX and install Poppler
(`brew install poppler`). The recorded reference build used Python 3.13.2,
TeX Live 2025, pdfTeX 1.40.27, and latexmk 4.86a. Core Python package versions
are pinned in [requirements.txt](requirements.txt).

</details>

### Where each number comes from

Paths are under [experiments/paper_experiments](experiments/paper_experiments/).

- **Factorial audit** (Fig. 3, extended Table III; 40.1% for `1111`).
  Saved input: `exp1_minimal_orbit_full_61/exp1_trials.csv` and
  `minimal_orbit_ehor_summary.csv`. `scripts/check_reproduction.py` recomputes the
  summary; `plot_publication_figures.py` and `make_paper_tables.py` generate the
  figure and table.
- **Equivariance demonstration** (Fig. 2). A deterministic Advection setup in
  `plot_equivariance_demo.py`; running the script simulates the reservoir.
- **Equal measurement-budget control** (extended Fig. 4). Saved input:
  `exp6_measurement_budget_control/exp6_budget_curve.csv`; plotted by
  `plot_publication_figures.py`.
- **IBM hardware, Advection K=8** (31.8%). Per-seed records, raw counts, and
  calibration under `exp4_measurement_visible_symmetry/hardware_ibm_advection_k8*/`;
  the 10-seed aggregate is `hardware_10seed_summary.csv` in the `..._10seed_...`
  folder. `scripts/check_reproduction.py` recomputes it.
- **WeatherBench** (extended Fig. 5; 5.608% full-sweep mean). Saved input:
  `exp7_weatherbench_realdata_stress/dataefficiency/datasweep_paired.csv`; plotted by
  `plot_weatherbench_dataefficiency.py`. The quick check recomputes the
  seed-cluster confidence intervals.
- **Readout and classical controls.** `exp8_readout_controls/`; see the
  [control guide](experiments/paper_experiments/exp8_readout_controls/README.md).
- **Dissipative spin-ring support.** `exp5_dissipative_spin_ring_realistic_k/`; see
  the [spin-ring guide](experiments/paper_experiments/exp5_dissipative_spin_ring_realistic_k/README.md).

## Repository map

| Path | Contents |
|---|---|
| [paper/qai2026](paper/qai2026/) | LaTeX sources and built PDFs. `main_6page.pdf` is the concise paper; `main.pdf` is the extended edition. Historical anonymous copies are kept alongside them. Figure 1 is a TikZ diagram under `tikz/`. |
| [experiments/paper_experiments](experiments/paper_experiments/) | Models, datasets, experiment scripts, saved results, and per-experiment notes. |
| [scripts/check_reproduction.py](scripts/check_reproduction.py) | Numerical checks and a paper-seed simulation. |
| [scripts/validate_handoff.py](scripts/validate_handoff.py), [ARTIFACT_CHECKSUMS.sha256](ARTIFACT_CHECKSUMS.sha256) | Integrity and packaging checks. |
| [reproduce_all.py](reproduce_all.py), [Makefile](Makefile) | One-command rebuild; optional shortcuts (run `make` to list them). |
| [HANDOFF.md](HANDOFF.md) | Validation record and maintenance notes. |
| [assets](assets/) | Images used in this README, including the award certificate. |

## Data and hardware requirements

Saved results are included for offline analysis. The exact WeatherBench2/ERA5
NetCDF subset is not included; [the preparation guide](experiments/paper_experiments/exp7_weatherbench_realdata_stress/README.md)
explains its public source, selection, and checksum. Install
[requirements-weather.txt](requirements-weather.txt) only for that rerun.
Some large simulation trial files are excluded but can be regenerated.

Archived IBM results can be analyzed without credentials. A **new hardware run**
is a separate, explicit operation requiring
[requirements-hardware.txt](requirements-hardware.txt), an IBM account, an
available backend, and QPU resources. Hardware noise and calibration change, so a
new run need not match archived measurements. The quickstart and CI submit no
hardware jobs.

## Cite

Please cite [the paper](https://arxiv.org/abs/2607.01187).
[CITATION.cff](CITATION.cff) contains the authors and machine-readable citation.

```bibtex
@article{baumann2026symmetryqrc,
  title = {Exploiting Symmetry in Quantum Reservoir Computing},
  author = {Baumann, Markus and Poppel, Michael and Gabor, Thomas and Zorn, Maximilian
            and Linnhoff-Popien, Claudia and Stein, Jonas},
  year = {2026},
  eprint = {2607.01187},
  archivePrefix = {arXiv},
  doi = {10.48550/arXiv.2607.01187}
}
```

## License

Software is covered by the [MIT License](LICENSE). The manuscript, figures, and
experimental outputs are provided for scientific reproducibility; third-party
data and venue materials retain their applicable terms.
