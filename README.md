# HAR-ESP32-Optimization

**Efficient Human Activity Recognition via Pruning and Quantization on ESP32 MCUs**

Bachelor's Thesis - Universitas Indonesia, 2024

## Overview

This repository contains the thesis research on optimizing Machine Learning models for Human Activity Recognition (HAR) on resource-constrained ESP32 and ESP32-S3 microcontrollers using pruning and quantization techniques.

## Key Features

- Multiple model architectures evaluated (MLP, 1D CNN, GRU, LSTM-CNN)
- Model optimization via pruning and quantization
- Performance comparison: ESP32 vs ESP32-S3 (with SIMD support)
- Complete training-to-deployment workflow for edge devices

## Dataset

**WISDM (Wireless Sensor Data Mining)**
- 51 subjects
- 6 activities: walking, jogging, stairs, sitting, standing, typing
- 6-axis sensor data (accelerometer + gyroscope)
- 20 Hz sampling rate
- 105,826 windowed samples (20 samples/window, 50% overlap)

## Model Architectures

| Model | Description |
|-------|-------------|
| MLP (Shallow) | Basic fully-connected network |
| 1D CNN | Temporal convolutions for sequence data |
| GRU | Gated Recurrent Unit for sequential patterns |
| LSTM-CNN | Hybrid combining LSTM and CNN layers |

## Repository Structure

```
├── LaTeX/                 # Thesis source files
│   ├── src/               # Chapter content
│   │   ├── 00-frontMatter/   # Abstract, foreword
│   │   ├── 01-body/          # Main chapters
│   │   └── 99-backMatter/    # Appendices
│   ├── assets/            # Figures and diagrams
│   │   ├── pics/             # Architecture diagrams, training plots
│   │   └── codes/            # Code samples
│   └── config/            # Settings and references
├── TinyHAR-ESP32.pdf      # Compiled thesis
└── README.md
```

## Hardware Targets

| Feature | ESP32 | ESP32-S3 |
|---------|-------|----------|
| Processor | Xtensa dual-core | Xtensa dual-core |
| Clock | Up to 240 MHz | Up to 240 MHz |
| SRAM | 520 KB | 520 KB |
| PSRAM | - | Up to 8 MB |
| SIMD | No | Yes |
| Bluetooth | 4.2 | 5.0 |

## Citation

```bibtex
@thesis{karima2024har,
  author  = {Azzam Muhammadi Rizqun Karima},
  title   = {Optimasi Model Machine Learning untuk Pengenalan Aktivitas Manusia
             pada Perangkat Edge Berbasis ESP32 dan ESP32-S3},
  school  = {Universitas Indonesia},
  year    = {2024},
  type    = {Bachelor's Thesis}
}
```

## License

This work is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike (CC BY-NC-SA)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Author

**Azzam Muhammadi Rizqun Karima**
Electrical Engineering, Universitas Indonesia

**Advisor:** Naufan Raharya, S.T., M.T., Ph.D.
