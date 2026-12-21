# Informe de calibración (2026-12-21)

642 presencias, 3311 filas en total, 6 temporadas validadas.

Validación dejando fuera una temporada completa cada vez (el modelo nunca ve la
temporada que predice). AUC: 0,5 = azar, 1 = perfecto.

| | AUC |
|---|---|
| Modelo calibrado (LightGBM) | 0.848 |
| Modelo heurístico actual | 0.518 |

**Se usa el modelo calibrado** en la previsión diaria (mezclado con el heurístico).

## Por temporada
| season | presencias | auc_modelo | auc_heuristico |
|---|---|---|---|
| 2014-15 | 11 | 0.967 | 0.906 |
| 2022-23 | 16 | 0.921 | 0.816 |
| 2023-24 | 32 | 0.920 | 0.645 |
| 2024-25 | 34 | 0.929 | 0.640 |
| 2025-26 | 496 | 0.835 | 0.485 |
| 2026-27 | 14 | 0.777 | 0.460 |

## Por especie (predicciones fuera de muestra)
| especie | presencias | auc_modelo | auc_heuristico |
|---|---|---|---|
| Amanita caesarea | 15 | 0.919 | 0.864 |
| Boletus aereus | 17 | 0.973 | 0.762 |
| Boletus pinophilus | 243 | 0.813 | 0.470 |
| Cantharellus cibarius | 10 | 0.975 | 0.433 |
| Imleria badia | 244 | 0.786 | 0.578 |
| Lactarius deliciosus | 42 | 0.898 | 0.669 |
| Lepista nuda | 13 | 0.764 | 0.534 |

## Variables más importantes
| variable | ganancia |
|---|---|
| doy_sin | 5073.576 |
| sp | 3327.241 |
| balance_30 | 2844.206 |
| ph | 2413.584 |
| elev | 1501.083 |
| doy_cos | 1229.334 |
| tmax_5 | 1120.360 |
| host_abeto | 940.241 |
| host_pino_montano | 861.347 |
| host_castano | 847.504 |
| host_roble | 841.407 |
| rain_14_21 | 782.216 |

Las citas de GBIF tienen sesgo de observación (más cerca de pueblos y caminos). Las
ausencias registradas en campo y los hallazgos propios con fecha exacta mejoran mucho el modelo.
