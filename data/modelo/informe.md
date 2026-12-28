# Informe de calibración (2026-12-28)

1385 presencias, 6676 filas en total, 11 temporadas validadas.

Validación dejando fuera una temporada completa cada vez (el modelo nunca ve la
temporada que predice). AUC: 0,5 = azar, 1 = perfecto.

| | AUC |
|---|---|
| Modelo calibrado (LightGBM) | 0.871 |
| Modelo heurístico actual | 0.480 |

**Se usa el modelo calibrado** en la previsión diaria (mezclado con el heurístico).

## Por temporada
| season | presencias | auc_modelo | auc_heuristico |
|---|---|---|---|
| 2010-11 | 13 | 0.929 | 0.782 |
| 2014-15 | 12 | 0.943 | 0.893 |
| 2018-19 | 16 | 0.884 | 0.792 |
| 2019-20 | 13 | 0.975 | 0.698 |
| 2020-21 | 27 | 0.958 | 0.498 |
| 2021-22 | 30 | 0.974 | 0.638 |
| 2022-23 | 47 | 0.936 | 0.787 |
| 2023-24 | 68 | 0.910 | 0.608 |
| 2024-25 | 83 | 0.938 | 0.612 |
| 2025-26 | 978 | 0.848 | 0.422 |
| 2026-27 | 72 | 0.915 | 0.486 |

## Por especie (predicciones fuera de muestra)
| especie | presencias | auc_modelo | auc_heuristico |
|---|---|---|---|
| Amanita caesarea | 36 | 0.930 | 0.737 |
| Boletus aereus | 41 | 0.919 | 0.660 |
| Boletus pinophilus | 500 | 0.829 | 0.421 |
| Cantharellus cibarius | 22 | 0.983 | 0.529 |
| Craterellus lutescens | 19 | 0.979 | 0.452 |
| Imleria badia | 512 | 0.809 | 0.523 |
| Lactarius deliciosus | 119 | 0.907 | 0.651 |
| Lactarius sanguifluus | 33 | 0.846 | 0.604 |
| Hydnum repandum | 19 | 0.967 | 0.569 |
| Lepista nuda | 29 | 0.753 | 0.583 |
| Craterellus cornucopioides | 18 | 0.980 | 0.586 |

## Variables más importantes
| variable | ganancia |
|---|---|
| sp | 10341.930 |
| doy_sin | 6486.120 |
| balance_30 | 4498.488 |
| ph | 3858.051 |
| host_castano | 3611.490 |
| elev | 3118.100 |
| host_abeto | 2203.536 |
| host_roble | 2062.272 |
| host_haya | 1734.272 |
| doy_cos | 1611.876 |
| host_pino_montano | 1530.247 |
| tmean_7 | 1158.051 |

Las citas de GBIF tienen sesgo de observación (más cerca de pueblos y caminos). Las
ausencias registradas en campo y los hallazgos propios con fecha exacta mejoran mucho el modelo.
