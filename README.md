# 💓 BioSignal-Lab — Procesamiento de bioseñales ECG y EMG

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white) ![NeuroKit2](https://img.shields.io/badge/NeuroKit2-6A5ACD?style=flat&logo=python&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)

Laboratorios y proyectos de **Bioseñales y Sistemas** (Bioingeniería UdeA), hechos con Juliana González y Juan José Cortés.

| Carpeta | Contenido |
|---|---|
| `01_adquisicion_ecg` | Adquisición de ECG por puerto serie (`PySerial.py`) y primer análisis. |
| `02_filtrado` | Diseño y aplicación de filtros digitales. |
| `03_ecg_emg` | Análisis de **ECG y EMG**: estadísticos, espectro y comparación entre sujetos. |
| `05_analisis_frecuencial` | FFT, ventaneo y *leakage*. |
| `proyecto1_ecg_arritmias` | Análisis de ECG de 12 derivaciones: detección de picos R, **variabilidad de la frecuencia cardiaca (HRV)** y caracterización de **arritmias** (`neurokit2`, `hrvanalysis`). |
| `proyecto3` | Procesamiento con **wavelets** (`pywt`) y análisis estadístico. |
| `informes/` | Informes de cada entrega. |

> Las bases de datos de señales (ECG de 12 derivaciones y registros en reposo en `.mat`) no se incluyen por su tamaño. Los notebooks indican la ruta donde deben quedar.

## 🚀 Uso
```bash
pip install numpy scipy pandas matplotlib seaborn statsmodels neurokit2 hrv-analysis PyWavelets
```

---

Hecho por [Juan Esteban Artunduaga](https://github.com/JuanEstebanAG) · Bioingeniería, Universidad de Antioquia.
