NeuroScan AI Portable

Run brain MRI classification, Grad-CAM visualization and single-slice U-Net segmentation locally on Windows x64. The React interface connects to a FastAPI backend running PyTorch. Both CPU and NVIDIA GPU installations use the same three trained checkpoints.

> [!IMPORTANT]
> This is an academic research prototype. A high model score cannot confirm or rule out a tumor. Use only authorized, de-identified images. Check for identifying text in the pixels before uploading.

[Prerequisites](#1-install-prerequisites) · [Download](#2-download-the-project-and-models) · [GPU](#option-a--nvidia-gpu) · [CPU](#option-b--cpu) · [Test](#4-test-the-website) · [Restart](#5-start-again-later) · [Troubleshooting](#troubleshooting)

## 1. Install prerequisites

Choose **one** setup. If you are unsure whether your GPU is supported, start with the CPU version.

| | Option A · NVIDIA GPU | Option B · CPU |
|---|---|---|
| Hardware | CUDA-capable NVIDIA GPU with a driver supporting CUDA 13.2 | Windows x64 PC, including Intel or AMD graphics |
| PyTorch build | `cu132` | `cpu` |
| Launch device | `cuda` | `cpu` |
| Expected performance | Faster inference on supported hardware | May take longer, especially with Grad-CAM |

Install these tools before opening **Windows PowerShell**.

| Software | Who needs it? |
|---|---|
| [Git for Windows](https://git-scm.com/download/win) | Everyone |
| [Git LFS](https://git-lfs.com/) | Everyone. Skip the separate installer if `git lfs version` already works. |
| [Python 3.11.9](https://www.python.org/downloads/release/python-3119/) | Everyone. Choose **Windows installer (64-bit)** and include the Python launcher and pip. |
| [NVIDIA graphics driver](https://www.nvidia.com/en-us/drivers/) | GPU setup only |
| Modern browser | Everyone. The optional automated browser tests use Microsoft Edge. |

Allow several GB of free disk space and internet access for the first installation. The original GPU setup used 16 GB RAM and an RTX 3050 Laptop GPU with 6 GB VRAM. These are observed specifications, not tested minimums.

**Setup handles the rest.** The `-LocalNode` option downloads Node.js 24.24.0 and npm 11.11.0 into `.tools`. The installer creates `.venv`, installs PyTorch 2.14.1 and TorchVision 0.29.1 for the selected device, installs [Python dependencies](requirements.txt) and runs `npm ci` using the [frontend lockfile](frontend/package-lock.json). No training dataset, separate CUDA Toolkit, database or Docker installation is required.

Run each PowerShell block in order. Stop if a command reports an error. The commands below use Windows PowerShell and set the execution policy for the individual script process only. Review the scripts before running them and follow any restrictions on managed computers.

```powershell
git --version
git lfs version
py -3.11 -c "import sys, struct; print(sys.version, struct.calcsize('P') * 8)"
Get-Command tar.exe
```

Check that Python reports version 3.11 and 64 bits.

## 2. Download the project and models

For a **new installation**, copy this block into PowerShell. It creates `NeuroScan-AI-Portable` in your Windows user folder. If that folder already exists, use your existing clone or choose another empty destination.

```powershell
git lfs install
git clone https://github.com/shijo-hex/NeuroScan-AI-Portable.git "$HOME\NeuroScan-AI-Portable"
```

For **new and existing clones**, run the following. If you cloned elsewhere, substitute your actual path in every `Set-Location` command.

```powershell
Set-Location "$HOME\NeuroScan-AI-Portable"
git lfs pull
git lfs fsck
Get-ChildItem .\checkpoints -Recurse -Filter *.pt | Select-Object FullName, Length
```

All three files are required before setup, even if you only plan to use classification.

| Checkpoint | Expected bytes |
|---|---:|
| `checkpoints/resnet50/resnet50_best.pt` | 282,690,739 |
| `checkpoints/efficientnet_b7/efficientnet_b7_best.pt` | 668,972,999 |
| `checkpoints/segmentation/best.pt` | 6,352,799 |
| **Total** | **958,016,537** |

A tiny text file beginning with `version https://git-lfs.github.com/spec/v1` is a pointer. Run `git lfs pull` in the clone to retrieve the actual weights. If the download fails, follow the [checkpoint and SHA-256 guide](docs/CHECKPOINTS.md). Never bypass a hash check or substitute untrusted weights.

## 3. Install and launch

Keep the same PowerShell window open in the project folder. Choose **A or B**. To keep both builds installed, use separate clones with their own virtual environments.

### Option A — NVIDIA GPU

Check that Windows detects your GPU and the driver supports CUDA 13.2.

```powershell
nvidia-smi
```

Install the GPU build once.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1 -Build cu132 -LocalNode
```

After `Setup complete`, check PyTorch and run the project tests.

```powershell
.\.venv\Scripts\python.exe -c "import torch; print(torch.__version__, torch.cuda.is_available())"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\verify.ps1
```

Expect `2.14.1+cu132 True` and `Verification passed.` Then start the application.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\start.ps1 -Device cuda -ApiPort 8010 -UiPort 5180
```

Continue to [Test the website](#4-test-the-website).

### Option B — CPU

Use this option without an NVIDIA GPU or when the installed GPU driver cannot support the CUDA build.

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1 -Build cpu -LocalNode
```

After `Setup complete`, check PyTorch and run the project tests.

```powershell
.\.venv\Scripts\python.exe -c "import torch; print(torch.__version__, torch.cuda.is_available())"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\verify.ps1
```

Expect `2.14.1+cpu False` and `Verification passed.` **False is expected on CPU.** Start the application with a two-minute browser request timeout.

```powershell
$env:VITE_TIMEOUT_MS = "120000"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\start.ps1 -Device cpu -ApiPort 8010 -UiPort 5180
```

## 4. Test the website

Leave the launcher running. Open a **second PowerShell window** and check the backend.

```powershell
Set-Location "$HOME\NeuroScan-AI-Portable"
Invoke-RestMethod http://127.0.0.1:8010/api/v1/ready
```

Look for `status = ready`, `models_loaded = True`, `ensemble = True` and `gradcam = True`. The device should be `cuda` for Option A or `cpu` for Option B.

| Local page | Address |
|---|---|
| Dashboard | [http://localhost:5180](http://localhost:5180) |
| MRI Analysis | [http://localhost:5180/analysis](http://localhost:5180/analysis) |
| API documentation | [http://127.0.0.1:8010/docs](http://127.0.0.1:8010/docs) |
| Model configuration | [http://127.0.0.1:8010/api/v1/models](http://127.0.0.1:8010/api/v1/models) |

These links open on the computer running the application. This guide explicitly selects ports 5180 and 8010. Without port arguments, the defaults are 5173 and 8000.

### Try a demo without patient data

Run this in the second window from the repository root.

```powershell
.\.venv\Scripts\python.exe -m backend.tests.test_dicom
```

Open **MRI Analysis → DICOM series**, select all three generated files in `results\synthetic`, inspect the series, select an eligible axial slice and analyze it. These geometric patterns test the workflow only. They have no diagnostic ground truth. See the [demo instructions](examples/README.md).

### Try a JPEG or PNG

1. Select a de-identified brain MRI in **MRI Analysis**. Use a single RGB or 8-bit grayscale frame up to 10 MiB, 4,096 pixels per side and 4,194,304 total pixels.
2. Keep the original proportions. The application automatically resizes and pads the image. No manual tumor cropping is required.
3. Check the preview, enable **Include Grad-CAM** and click **Analyze MRI**.
4. Review the ResNet-50 and EfficientNet-B7 predictions, the ensemble result and all four class scores. Test the overlay blend and zoom controls.
5. Choose **Download PDF** and confirm the report opens and matches the displayed result.

The optional `examples/t1ce-validation.png` is excluded from Git. Supply your own authorized sample for this test. Session history is held in browser memory. Saved PDFs and overlays contain image pixels and remain on disk.

### Test single-slice segmentation

For real images, confirm the sequence only when documentation establishes that it is contrast-enhanced T1 MRI. For a JPEG or PNG, choose **Run segmentation** after classification. For an eligible DICOM slice, select **Include U-Net segmentation** before analysis. Check the mask opacity control and the additional PDF page.

JPEG and PNG results give pixel counts only. Physical area requires valid DICOM spacing. This release does not estimate tumor volume or growth. See [segmentation instructions](docs/STAGE11.md) and [DICOM limitations](docs/DICOM_LIMITATIONS.md).

### Optional automated live test

The ordinary `verify.ps1` command checks package integrity, dependencies, backend tests, frontend lint, unit tests and the production build. The live suite also exercises inference, DICOM, segmentation, browser interaction and PDF exports.

Keep the website running. Install Microsoft Edge and make both Poppler utilities `pdfinfo.exe` and `pdftoppm.exe` available on PATH. Open a new PowerShell window after changing PATH.

```powershell
Set-Location "$HOME\NeuroScan-AI-Portable"
Get-Command pdfinfo.exe, pdftoppm.exe
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\verify.ps1 -Live -ApiPort 8010 -UiPort 5180
```

Expect `Verification passed.` Avoid simultaneous uploads during the tests. Passing the suite confirms software behavior, not diagnostic accuracy.

## 5. Start again later

Press **Ctrl+C** in the launcher window to stop both services. On subsequent runs, use just one of the following blocks. Do not repeat the clone or setup steps.

**NVIDIA GPU**

```powershell
Set-Location "$HOME\NeuroScan-AI-Portable"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\start.ps1 -Device cuda -ApiPort 8010 -UiPort 5180
```

**CPU**

```powershell
Set-Location "$HOME\NeuroScan-AI-Portable"
$env:VITE_TIMEOUT_MS = "120000"
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\start.ps1 -Device cpu -ApiPort 8010 -UiPort 5180
```

## Troubleshooting

| Problem | What to check |
|---|---|
| `py` is not recognized | Install Python 3.11 x64 with the launcher, reopen PowerShell and run `py -3.11 --version`. |
| Missing or tiny checkpoint | Run `git lfs pull` and `git lfs fsck`. Check repository LFS availability and the [expected hashes](docs/CHECKPOINTS.md). |
| Missing Node or npm | Run the selected setup command with `-LocalNode`. A global Node installation is optional. |
| CUDA unavailable | Check the driver with `nvidia-smi` and verify the PyTorch build. Use Option B if the GPU is unsupported. |
| Browser times out | Increase `VITE_TIMEOUT_MS` before launch and restart. Automated tests have separate time limits. |
| Port already in use | Reuse the existing application or choose another free pair of ports. Match the URLs and live verification arguments. |
| Website says offline | Check the launcher output and the readiness endpoint. Keep both services running. |
| HTTP 429 | One inference is already running. Wait for it to finish. |
| PDF live test fails | Confirm Edge, `pdfinfo` and `pdftoppm` are available. These utilities are only needed for automated PDF checks. |

## How the prediction works

ResNet-50 receives a 224 × 224 input and EfficientNet-B7 receives a 600 × 600 input. Each network produces probabilities for glioma, meningioma, no tumor and pituitary tumor. The ensemble averages the two probabilities for each class and selects the largest average. It is not a third independent classifier.

Both Grad-CAM maps explain the ensemble-selected class. They show which regions influenced the scores and cannot establish tumor boundaries. A single slice cannot rule out disease elsewhere in an examination.

## Configuration and documentation

For optional settings, copy [.env.example](.env.example) to `.env` in the repository root if you have no existing `.env`. Use unquoted `KEY=value` lines. Launch arguments override ports and device. Shell variables take precedence over `.env`. Keep the API on a local HTTP origin with an explicit port and no `/api/v1` suffix. Never put secrets in `VITE_` variables.

- [API documentation](docs/API_DOCUMENTATION.md)
- [DICOM conversion methodology](docs/DICOM_IMPORT_METHODOLOGY.md)
- [Checkpoint verification](docs/CHECKPOINTS.md)
- [Package audit](PORTABLE_PACKAGE_REPORT.md)
- [Licensing checklist](LICENSE_GUIDANCE.md)

## Research limitations

The [Stage 9 internal image-level evaluation](docs/RESEARCH.md) reported 94.98% accuracy for ResNet-50, 93.23% for EfficientNet-B7 and 94.85% for the ensemble. These results describe that dataset only. Patient independence and performance on unfamiliar hospital scans remain unverified. The dashboard displays aggregate validation metrics. Individual model scores are not calibrated clinical probabilities.

Review the licensing checklist before redistribution. The repository does not grant a general reuse license.
