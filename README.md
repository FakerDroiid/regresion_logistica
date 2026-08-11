# Detección de fraude con regresión logística

En este proyecto uso el dataset PaySim para detectar transacciones fraudulentas. Como los fraudes son muy pocos, no tomo la exactitud como métrica principal. Reviso precisión, *recall*, F2, ROC-AUC, PR-AUC y la matriz de confusión.

## Qué incluye

- Lectura del CSV por bloques para no cargar los 6.3 millones de filas de golpe.
- Muestra uniforme con semilla fija, sin balancear artificialmente la prueba.
- Revisión de faltantes, duplicados, tipos de transacción y desbalance.
- División estratificada 70/15/15 para entrenamiento, validación y prueba.
- Preprocesamiento y regresión logística dentro de un `Pipeline`.
- `class_weight="balanced"` para ayudar con la clase minoritaria.
- Umbral elegido con F2 solamente en validación.
- Comparación de dos modelos sobre las mismas filas de prueba.

## Los dos modelos

1. **Auditoría:** usa balances anteriores y posteriores. Sirve para revisar una operación después de procesarla.
2. **Pre-transacción:** quita `newbalanceOrig`, `newbalanceDest`, diferencias derivadas y `origin_emptied`. Este es el resultado que sí se puede tomar como referencia para intentar bloquear una operación antes de ejecutarla.

Los IDs completos `nameOrig` y `nameDest` no se usan porque tienen demasiados valores distintos. `isFlaggedFraud` tampoco se usa como predictor porque ya es el resultado de otra regla antifraude.

## Resultado de la corrida incluida

El notebook quedó ejecutado con una muestra uniforme del 2 % y semilla 42:

- 6,362,620 filas revisadas.
- 127,252 filas en la muestra.
- 147 fraudes en total y 22 en prueba.
- Prevalencia de fraude en prueba: 0.1153 %.

| Modelo | Umbral F2 | ROC-AUC | PR-AUC | Precisión | Recall | TP | FP | FN |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Auditoría | 0.997536 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 22 | 0 | 0 |
| Pre-transacción | 0.970458 | 0.9775 | 0.0305 | 0.0426 | 0.4545 | 10 | 225 | 12 |

El resultado perfecto del primer modelo no significa que pueda detectar fraude en tiempo real. Ese modelo ya conoce cómo quedaron los balances después de la operación. Al quitar esa información, el segundo modelo baja bastante: detecta 10 de 22 fraudes y genera 225 falsas alarmas. Esa comparación es más honesta.

Aunque ROC-AUC sigue siendo alto en el segundo modelo, PR-AUC y la precisión muestran que el problema sigue siendo difícil por el desbalance.

## Cómo ejecutarlo

Requiere Python 3.10 o superior.

```bash
python -m venv .venv
```

En Windows:

```powershell
.venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter lab
```

En macOS o Linux:

```bash
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

El notebook descarga el archivo desde el bucket público de la materia. También se puede indicar una copia local y cambiar la fracción de muestra:

```powershell
$env:FRAUD_DATA_PATH = "C:\ruta\Fraud.csv"
$env:FRAUD_SAMPLE_FRACTION = "0.05"
jupyter lab
```

Con `FRAUD_SAMPLE_FRACTION=1` se usan todas las filas.

## Archivos

- `1_regresion_logistica_fraude.ipynb`: análisis, modelos, gráficas y resultados.
- `requirements.txt`: dependencias.
