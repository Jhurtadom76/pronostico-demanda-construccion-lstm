# Pronóstico a 30 días de la demanda eléctrica del sector construcción en Colombia con redes LSTM

Pronóstico diario, con 30 días de anticipación, de la demanda de energía eléctrica del sector construcción (CIIU sección F) en el mercado no regulado colombiano. El modelo principal es una red neuronal LSTM con arquitectura codificador–decodificador. Se compara con un pronóstico ingenuo estacional, Holt-Winters, SARIMAX y una red perceptrón multicapa con rezagos (MLP-NARX).

## Datos

Demanda comercial horaria del mercado no regulado por subactividad CIIU, publicada por XM S.A. E.S.P. (métrica `DemaComeNoReg`, entidad `CIIU`), entre el 1 de enero de 2021 y el 5 de diciembre de 2026.

## Resultados

Evaluación fuera de muestra en 97 orígenes semanales (enero de 2025 a noviembre de 2026):

| Modelo | MAPE (%) | Error en la energía de 30 días (%) |
|---|---|---|
| Ingenuo estacional | 11,62 | 6,17 |
| Holt-Winters | 10,78 | 7,87 |
| MLP-NARX | 9,85 | 4,45 |
| LSTM codificador–decodificador | 9,10 | 5,26 |
| SARIMAX | 8,35 | 4,41 |
| Combinación LSTM + SARIMAX | 8,26 | 4,01 |

## Uso

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn holidays tensorflow
```

1. Descomprimir `demanda_construccion_subactividad_horaria.zip` en la misma carpeta del pipeline.
2. Ejecutar `pronostico_demanda_construccion_LSTM.ipynb`.

El cuaderno genera las carpetas `figuras/` y `resultados/`.

## Archivos

- `pronostico_demanda_construccion_LSTM.ipynb`: cuaderno completo.
- `demanda_construccion_subactividad_horaria.zip`: datos de entrada.
