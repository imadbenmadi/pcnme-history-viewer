# PCNME results viewer

Replays of the PCNME experiments, as they happened: cars moving through the fog zones, every task
travelling to where it was placed and coming back on time, late or not at all, the queues filling, the
agent's decisions. Every scenario and method on the VFC grid and on real Luxembourg traffic (LuST), seeds
3000, and recordings of the Docker testbed runs (the testbed itself runs from the code, with Docker).
Everything on screen comes from the runs' logs; nothing is simulated in the page. Exported 25 Nov 2026.

[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24500522.svg)](https://doi.org/10.5281/zenodo.24500522)
[![Code DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24526626.svg)](https://doi.org/10.5281/zenodo.24526626)

**Website: [https://imadbenmadi.github.io/pcnme-history-viewer/](https://imadbenmadi.github.io/pcnme-history-viewer/)** (nothing to install): what PCNME is, the results, the animated
explainers, the paper and the data, with a button for each map. **The viewer alone:**
[https://imadbenmadi.github.io/pcnme-history-viewer/viewer/](https://imadbenmadi.github.io/pcnme-history-viewer/viewer/#vfc/S3/pcnme/3000/fast/greedy) plays PCNME next to Greedy in S3.

![PCNME and Greedy side by side](https://raw.githubusercontent.com/imadbenmadi/pcnme-src/main/docs/img/viewer-compare-s3.png)

Click a zone, a car or a task to see its details. **Keys:** Space play/pause · arrow keys step ·
`[` `]` speed · H hide the bar · F full screen · Esc close the panel. The address keeps the selection, so a
view can be shared as a link.

## Run it on your machine

Requires Python 3.9 or newer; nothing else is installed.

| | Windows | Linux / macOS |
| --- | --- | --- |
| Start | double-click `start.bat` | `./start.sh` |
| Stop | double-click `stop.bat` | `./stop.sh` |

It opens at http://127.0.0.1:8765.

## Source

PCNME is the MSc thesis of Imed-eddin Benmadi (ELTE, supervised by Ali Abosinnee). The code, the paper and how
it all works: [pcnme-src](https://github.com/imadbenmadi/pcnme-src). This folder was generated from it with
`uv run python -m pcnme.viewer.export`. Code: MIT. Data: CC BY 4.0.
