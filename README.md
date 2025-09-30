# Proyecto Final UTN — Churn Telco (Grupo H)

Modelo de **clasificación** para predecir la **probabilidad de baja (churn)** y **priorizar la retención** vía **ranking Top-N**. Pipeline **reproducible y sin fuga de datos**, **umbral operativo** (Recall ≈ 0,70) y evaluación **técnica + negocio** (Top-N, ROI proxy).

> **Equipo:** Federico C. S. O. Giglio · Julián Manrique · Valentín Lamas · Joaquín Costales · Juan C. Guzmán  
> **Informe:** `reports/Proyecto_Final_UTN_Churn_Informe_Grupo_H_extenso.docx`

---

## 1) Estructura del repositorio

```
PROYECTO_FINAL_UTN/
├─ notebooks/
│  ├─ 01_eda.ipynb
│  └─ 02_preproc_baseline.ipynb      # ENTRENAMIENTO + EVALUACIÓN (umbral, Top-N, ROI)
├─ src/
│  ├─ data_utils.py                  # carga/validaciones
│  ├─ features.py                    # feature engineering (services_count, tenure_band, etc.)
│  ├─ modeling.py                    # pipelines, entrenamiento, evaluación
│  └─ metrics.py                     # métricas, Top-N, ROI proxy
├─ data/
│  ├─ raw/                           # colocar aquí el dataset fuente (no versionar)
│  └─ processed/                     # salidas limpias (no versionar)
├─ models/
│  ├─ logreg_final.pkl               # pipeline completo final
│  ├─ final_thresholds.json          # umbral(es) calibrados
│  ├─ roi_proxy.json                 # supuestos/resultado ROI proxy
│  ├─ benchmark_topN.json
│  └─ benchmark_topN_final.json
├─ reports/
│  ├─ lift_deciles_holdout.csv
│  └─ plots/
│     ├─ calibration_curve.png
│     └─ lift_deciles.png
├─ requirements.txt
├─ .gitignore
└─ README.md
```

> **No subir** datos ni modelos pesados al repo. Usar `.gitkeep` en carpetas vacías o **Git LFS** si fuese imprescindible.

---

## 2) Requisitos

- **Python 3.10+**  
- Paquetes clave: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `xgboost` (opcional), `jupyter`  
- Ver `requirements.txt` con **versiones fijas** (especialmente `scikit-learn` si se usa `logreg_final.pkl`).

---

## 3) Instalación (entorno limpio)

```bash
# clonar el repo
git clone https://github.com/<usuario>/<repo>.git
cd <repo>

# entorno virtual
python -m venv .venv
# Linux/Mac:
source .venv/bin/activate
# Windows (PowerShell):
.venv\Scripts\Activate.ps1

# instalar dependencias
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 4) Datos

1) Descargar Telco Customer Churn (IBM/Kaggle).  
2) Guardar como **`data/raw/telco.csv`** (o nombre equivalente).  
3) Chequeo rápido: ~**7043 filas**, **21 columnas** originales.

> Si usás otro nombre/ruta, actualizalo en los notebooks o en `src/data_utils.py`.

---

## 5) Ejecución (pipeline reproducible)

### Local (Jupyter/VSCode)
1. Abrí y corré en orden:
   - **`01_eda.ipynb`** → EDA, calidad, conversión de `TotalCharges`, unificación de categorías.
   - **`02_preproc_baseline.ipynb`** → **pipeline completo** (imputación, escalado, OHE, rare binning, **features de negocio**), **entrenamiento**, **calibración de umbral (Recall≈0,70)**, **Top-N** y **ROI proxy**.
2. Salidas generadas/actualizadas:
   - `data/processed/telco_clean.csv`
   - `models/logreg_final.pkl`, `models/final_thresholds.json`, `models/roi_proxy.json`,
     `models/benchmark_topN.json`, `models/benchmark_topN_final.json`
   - `reports/lift_deciles_holdout.csv`, `reports/plots/calibration_curve.png`, `reports/plots/lift_deciles.png`

### Colab
- Montar Drive o subir repo, y **usar rutas relativas** (p. ej., `data/raw/telco.csv`).  
- Evitar rutas absolutas de Colab (`/content/drive/...`). Centralizar rutas en variables o `config`.

---

## 6) Métricas objetivo (esperadas)

- **Modelo final:** Regresión Logística (pipeline completo).
- **Holdout (umbral ≈ 0,599):**  
  - ROC-AUC ≈ **0,8408**  
  - PR-AUC ≈ **0,6464**  
  - Precisión ≈ **0,577** · Recall ≈ **0,702** · F1 ≈ **0,633**
- **Top-N (10%)**: Precisión ≈ **0,72**; Recall ≈ **0,27**, superando reglas heurísticas.
- **ROI proxy** (supuestos ejemplo): superior a reglas simples.

> Puede variar levemente según versiones/semilla. Usar **`random_state=42`** de forma consistente.

---

## 7) Umbral operativo & Top-N

- Política: fijar **Recall ≈ 0,70** para no perder clientes de alto riesgo manteniendo **Precisión** razonable.  
- Ajustes:
  - +Capacidad → bajar umbral (↑Recall, ↓Precisión)  
  - −Capacidad → subir umbral (↓Recall, ↑Precisión)
- **Top-N** (10–20%): priorizar llamadas/ofertas por **ranking de score**. Registrar N/umbral en config/notebook.

---

## 8) Reproducibilidad

- **Pipeline único**: imputación (mediana/moda), escalado (Std/MinMax), OHE con categorías no vistas, **rare binning**, y **features de negocio** (`services_count`, `tenure_band`, `charges_per_tenure`, `contract_monthly`) + modelo.  
- **Sin fuga**: todo el preprocesamiento vive **dentro** del pipeline; validación con CV y **único holdout**.  
- **Versionado**: fijar versiones en `requirements.txt`; si se comparte `.pkl`, usar **misma** versión de `scikit-learn`.

---

## 9) Despliegue (resumen)

- Exportar `models/logreg_final.pkl`.  
- Job batch (diario/semanal) que calcula **score** + **ranking Top-N**.  
- Monitoreo:
  - Técnico: ROC-AUC, PR-AUC, KS, drift de datos/performance.  
  - Negocio: tasa de contacto, aceptación, retención incremental, margen neto.  
- Re-entrenar si cae PR-AUC > 10% o cambia el mix.

---

## 10) Solución de problemas (FAQ)

- **Dataset no encontrado** → verificar `data/raw/telco.csv`.  
- **Resultados distintos** → `random_state=42` + mismas versiones (`pip freeze`).  
- **Error al cargar `.pkl`** → incompatibilidad de `scikit-learn`. Usar la versión del `requirements.txt` que lo generó.  
- **ImportError / paquete faltante** → `pip install -r requirements.txt` en entorno limpio.  
- **Rutas rotas (Colab)** → reemplazar por **rutas relativas** al root del repo.

---

## 11) Contribución / Mantenimiento

- PEP8, notebooks con celdas limpias (evitar outputs pesados).  
- PRs: descripción clara, reproducibilidad local y evidencias (métricas/gráficos).  
- Issues: versión de Python, extracto de `pip freeze` (scikit-learn), pasos para reproducir, logs.

---

## 12) Licencia

Uso académico/educativo (UTN). Para otra licencia, agregar archivo `LICENSE`.

---

## 13) Agradecimientos

Docentes UTN y comunidad open-source (scikit-learn, pandas, numpy, etc.).

---

### Checklist previo a publicar en GitHub

- [ ] `requirements.txt` con **versiones fijas**.  
- [ ] `.gitignore` ignora `data/*`, `models/*`, `.ipynb_checkpoints/`, `__pycache__/`.  
- [ ] `data/raw/` con el dataset **local** (no versionado).  
- [ ] Notebooks usan **rutas relativas**.  
- [ ] `reports/` contiene el **.docx** final (opcional).  
- [ ] README actualizado (este archivo).
