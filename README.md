# Bridge-Deck Vision Pipeline: Camera-Based Vibration Analysis (Sensors 2026)

Analysis pipeline behind the camera results in

> A. Ajmal, J. Won, C. Shim, "Camera-Based Vibration Measurement of a Wind-Tunnel Bridge-Deck Model: Acquisition Performance and Spectral Characterization," *Sensors*, 2026. [doi:10.3390/s26237647](https://doi.org/10.3390/s26237647)

It re-analyses wind-tunnel recordings of a bridge-deck model, made with **3 × Sony RX10 IV cameras tracking AprilTag markers** (ROS1 bags), against laser displacement references. It quantifies how **frame timing, dropped frames and detection completeness** affect the frequency and amplitude estimates of camera-based vibration measurement.

![Wind-tunnel setup: AprilTag markers on the bridge-deck model end, three cameras, laser reference sensors](docs/figures/setup_photos.jpg)
<sub>Test setup: AprilTag markers on the model end (a, b), three Sony RX10 IV cameras (c), laser reference sensors (d).</sub>

**Status:** the stages used for the published paper are complete. Work for a follow-up paper continues on this branch. Raw recordings are not public; paths are set in `config/paths.yaml`.

## Approach

<p align="center"><img src="docs/figures/study_architecture.png" width="760" alt="Study architecture: real-time acquisition (Study I) and record-first offline analysis (Study II)"></p>

- **Staged and gated:** each stage (S1 timing census → S2 detection → S3 estimators → S4 pose chain → S5 laser → S6 comparison → S7 figures) runs only after the previous stage's written acceptance check passes.
- **Single source of numbers:** manuscript values come from `results/ledger.csv` and are checked automatically (`scripts/check_number_ledger.py`); nothing is typed by hand.
- **No tuning toward the reference:** camera intrinsics come from the recordings' `camera_info`; parameters are never adjusted to improve agreement with the laser.

## Run

```bash
git clone https://github.com/ammarajmal/bridge-deck-vibration-vision-analysis.git && cd bridge-deck-vibration-vision-analysis
uv sync          # Python 3.12
uv run pytest -q
uv run bvp --help
```

## Layout
| Path | Purpose |
|---|---|
| `src/bridgedeck/` | package: `paths`, `census` (S1), more per stage |
| `config/paths.yaml` | every input/output location |
| `stages/` | stage notes and one-off scripts |
| `results/` | small tracked results (CSV/JSON, ledger) |
| `outputs/` | large generated files (not in git) |
| `docs/` | decisions, reference audit of the older code, stage plan |
| `tests/` | pytest |

Figures are from the Sensors paper above (open access, CC BY 4.0).

## Author

**Ammar Ajmal**, PhD (Chung-Ang University, Seoul), Robotics Perception & Computer Vision Engineer
[LinkedIn](https://www.linkedin.com/in/ammarajmal) · [Google Scholar](https://scholar.google.com/citations?user=x70zFbcAAAAJ) · [GitHub](https://github.com/ammarajmal)
