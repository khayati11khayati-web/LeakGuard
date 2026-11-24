# 💧 LeakGuard — Edge AI Acoustic Event Detection / Water-Leak Detector (TinyML)

> **An always-listening TinyML ear that hears a running faucet through the noise.**


A keyword-spotting-style **audio event detector** that recognises the sound of a **running faucet** versus **background (crowd) noise**, trained in **Edge Impulse** with **MFCC** features and deployed to a TI **LAUNCHXL-CC1352P1** fitted with the **CC3200AUDBOOST** audio BoosterPack.

<p align="center"><img src="images/01_hardware_setup.jpg" width="360"> <img src="images/07_feature_explorer.jpg" width="360"></p>

## Results

| Metric | Value |
|---|---|
| Validation accuracy (int8) | **100 %** |
| On-device prediction (faucet / noise) | **≈ 99.7 %** confidence |
| Inference time · peak RAM · flash (EON, RAM-optimised) | 4 ms · 12.6 KB · 45.6 KB |

| Noise | Faucet |
|---|---|
| <img src="images/11_result_noise.jpg" width="380"> | <img src="images/12_result_faucet.jpg" width="380"> |

## Hardware & Software

- TI **LAUNCHXL-CC1352P1**
- TI **CC3200AUDBOOST** audio BoosterPack (microphone + codec)
- **Edge Impulse Studio / CLI**, TI **UniFlash**, Node.js ≥ 14, Python 3

## ML Pipeline (Impulse)

| Stage | Configuration |
|---|---|
| Data acquisition | Audio @ **16 kHz**, 30 s recordings, 10 samples per class (`faucet`, `noise`) |
| Pre-processing | **MFCC** (Mel-Frequency Cepstral Coefficients) – spectrogram-like features |
| Learning block | Keras **neural network classifier** → `faucet` / `noise` |
| Deployment | LAUNCHXL-CC1352P1 firmware, EON™ compiler, quantized int8 |

## Reproduce

```bash
npm install -g edge-impulse-cli --force
./scripts/flash_firmware.sh
edge-impulse-daemon --clean
```

1. Record `faucet` and `noise` samples from the board's microphone.
2. Impulse: Time-series (audio) → **MFCC** → **Classification (NN)**.
3. Generate features and check the Feature Explorer for separation.
4. Train (target > 80 %), review the confusion matrix, then run Live Classification.
5. Deploy for **LAUNCHXL-CC1352P1**, flash the binary, run `edge-impulse-run-impulse`.

## Gallery

| Dataset | Impulse | MFCC params | Training |
|---|---|---|---|
| <img src="images/02_dataset.jpg" width="200"> | <img src="images/03_impulse_design.jpg" width="200"> | <img src="images/04_mfcc_params_faucet.jpg" width="200"> | <img src="images/06_nn_training_performance.jpg" width="200"> |


## Concepts Covered

- End-to-end TinyML workflow: data → features → training → deployment
- Trade-off between feature-extraction cost (MFCC) and on-device latency
- Practical issues: dataset balancing, noise robustness and overfitting
- Applications: leak detection, predictive maintenance, automotive acoustic monitoring

## Authors

- **Shrinath Abhay Palwankar**
- **Khayati**
