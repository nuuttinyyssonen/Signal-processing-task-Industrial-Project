# Signal-processing-task-Industrial-Project

## Setup

Create and activate a virtual environment from the repository root, then install
the application dependencies. The activation command depends on your operating
system.

macOS (Terminal):

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy pandas scipy matplotlib pytest customtkinter
python src/main.py
```

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install numpy pandas scipy matplotlib pytest customtkinter
python src\main.py
```

The `.venv` directory is a local development environment and is not required
for users running the packaged macOS or Windows application.

## Building a macOS application archive

The PyInstaller spec builds an Apple silicon `.app` bundle without including signal data. From the repository root, install the build dependency and create the app and submission archive:

```
python -m pip install -r requirements-build.txt
python -m PyInstaller --noconfirm --clean \
  --distpath /tmp/signal-viewer-dist \
  --workpath /tmp/signal-viewer-build \
  SignalViewer.spec
mkdir -p /tmp/signal-viewer-submission dist
cp -R "/tmp/signal-viewer-dist/Signal Viewer.app" /tmp/signal-viewer-submission/
cp packaging/README-macos.txt /tmp/signal-viewer-submission/README.txt
ditto -c -k --norsrc --noextattr --noacl --keepParent \
  /tmp/signal-viewer-submission /tmp/Signal-Viewer-macos-arm64.zip
cp /tmp/Signal-Viewer-macos-arm64.zip dist/
```

The archive is `dist/Signal-Viewer-macos-arm64.zip`. Builds are platform-specific; this command creates an Apple silicon macOS app and is not a Windows or Intel Mac build. The app is ad-hoc signed but not Developer ID signed or notarized, so macOS may require approval in Privacy & Security on first launch.

CSV conversions are cached in `~/Library/Caches/SignalViewer/converted` on macOS, so the app does not need write access beside the selected source file.

## Building a Windows application archive

Build the 64-bit Windows application on Windows from the repository root. PyInstaller builds are platform-specific; this does not create a macOS app. In PowerShell:

```powershell
python -m pip install -r requirements-build.txt
python -m PyInstaller --noconfirm --clean `
  --distpath build\windows-dist `
  --workpath build\windows-work `
  SignalViewer-windows.spec
New-Item -ItemType Directory -Force build\windows-submission, dist | Out-Null
Copy-Item -Recurse -Force "build\windows-dist\Signal Viewer" build\windows-submission
Copy-Item packaging\README-windows.txt build\windows-submission\README.txt
Compress-Archive -Path build\windows-submission\* `
  -DestinationPath dist\Signal-Viewer-windows-x64.zip -Force
```

The archive is `dist/Signal-Viewer-windows-x64.zip`. Extract it and run `Signal Viewer\Signal Viewer.exe`. The archive contains the application and its runtime files, but no signal data. CSV conversions are cached in `%LOCALAPPDATA%\SignalViewer\converted`.

## Data conversion

`src/convert.py` reads the large signal CSV (columns `adc1,adc2`) in chunks, so the whole file is never loaded into memory, and writes the samples to a compact binary file (`signal.u16`, 2-byte unsigned integers, adc1 and adc2 interleaved) plus a `meta.json` with the sample count and sample rate.

Run from the repo root:

```
python src/convert.py data/example_signal.csv data/example_out
```

Output goes to `data/example_out/`. Requires `numpy` and `pandas`.

## Gaussian smoothing

Smooth each channel in the converted binary and write a separate `float32` output directory:

```
python src/smooth.py data/example_out/signal.u16 data/smoothed_out --sigma-ms 0.04
```

The output contains an interleaved `signal.f32` file and a `meta.json` recording the dtype and smoothing settings. The input binary is left unchanged. The default sigma is 0.04 ms (2 samples at 50 kHz); adjust it for the signal and verify the result with `src/compare_smoothing.py`. Use `get_samples_in_range` from `check.py` to read time ranges from either the original `uint16` data or smoothed `float32` output; it selects the format from metadata.

In the desktop viewer, select a `.csv`, `.u16`, or `.f32` signal and use the checkboxes in the file card to toggle baseline removal (0.3 s rolling median) and Gaussian smoothing (0.04 ms sigma) on the selected sensor. When CWT peak detection is enabled, it uses the selected processing options; baseline removal uses a reduced-rate rolling-median approximation during detection for speed, while the detailed plot uses the full rolling median. Changing either checkbox restarts detection. The source file is not modified.

## CWT peak detection

`src/cwt_peak_detection.py` provides `detect_peaks_cwt`, based on
`scipy.signal.find_peaks_cwt`. It processes 1,000,000 core samples per chunk
plus a bounded overlap so peaks close to chunk boundaries are retained. Each
chunk's median is used as its local baseline; detected candidates are then
confirmed with CWT on a small local window. This keeps memory use bounded for
long, memory-mapped signals. Set `chunk_size` to adjust the core chunk size,
and set `widths` to the expected peak widths in samples. The function returns
peak indexes, times, amplitudes, prominence, and polarity; downward peaks are
ignored by default. The default widths (100-1000 samples) suit the broad peaks
in the example dataset; adjust them for other signals. The defaults use a
100-unit prominence threshold, 0.3-second minimum peak distance, and a 50-unit
height above the local median baseline. The height threshold rejects
low-amplitude zero-like events while retaining the 45 middle, high, and low
peaks.


## Tests for data conversion

Run tests with:
`pytest -v`
