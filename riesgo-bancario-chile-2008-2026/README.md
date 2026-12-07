# Monitor de Riesgo del Sistema Bancario Chileno (2008–2026)

Análisis cuantitativo integral del riesgo crediticio, territorial y sistémico de la banca chilena bajo metodología **CRISP-DM**, construido directamente sobre series oficiales de la API **SIETE** del Banco Central de Chile (`bcchapi`) y estadísticas de la **CMF** (`2001–2026`).

![Monitor Integrado de Riesgo del Sistema Bancario Chileno](monitor_riesgo_bancario_chile.png)

---

## Resumen Ejecutivo y Hallazgos Clave (Corte Noviembre 2026)

1. **Paradoja Bancaria 2026 (Solvencia Récord vs. Meseta de Mora Alta):**
   Al cierre del corte (`2026-09` mensual / `2T 2026` FSI), la banca chilena opera en un régimen de estancamiento crediticio y morosidad elevada (**Mora Nacional Total `2,58%`**, con **Vivienda en `2,66%`** tras una transmisión más lenta pero persistente), amortiguado por niveles récord de capital (**`Tier 1 / APR = 13,29%`**), rentabilidad sólida (`ROA` mediano de `1,69%` en `R2`), cobertura de provisiones superior al `100%` (inferida de `fsi_mora_neta_pat < 0`) y condiciones crediticias de la Encuesta de Crédito Bancario del BCCh (`ECB`) ya normalizadas (`0,0`).

2. **Transmisión Secuencial y Cronificación de la Morosidad:**
   Ante el shock inflacionario (`IPC 14,1%`) y monetario (`TPM 11,25%`) de `2022–2023`, el deterioro crediticio se propagó de forma asincrónica: **Consumo (`~6` meses)** → **Comercial (`~15` meses)** → **Vivienda (`≥18` meses)**. Aunque desde `2024` el stock nominal de mora temprana de personas (`<90 días`) se estabilizó —implicando una ligera contracción real al descontar inflación—, el tramo grave (`≥90 días`) siguió escalando hasta concentrar cerca del **`37%`** del monto moroso total (vs. `~30%` prepandemia), evidenciando mayor persistencia de cartera deteriorada.

3. **Tres Regímenes Macro-Financieros (`PCA + GMM K = 3`, `2009–2026`):**
   Tres componentes principales resumen el **`73,0%`** de la varianza de 7 indicadores macro-financieros. El modelo `GaussianMixture` (`covariance_type="diag"`, `Silhouette = 0,282`) clasifica los `213` meses históricos sin usar morosidad como insumo:
   - **R0 — Emergencia / Piso Monetario (`30` meses: `2009–2010` y `2020–2021`):** `TPM 0,50%`, `Desocupación 10,23%`, con trayectoria divergente de mora por la inyección extraordinaria de liquidez de `2020–2021`.
   - **R1 — Expansión Crediticia Normal (`122` meses: `2010–2020`):** `Colocaciones reales +5,87%`, `Desocupación 6,92%`, `Mora Total 1,99%`.
   - **R2 — Tensión Monetaria y Estancamiento Post-Shock (`61` meses: fines `2021–2026`):** `Colocaciones reales -0,30%`, `Mora Total 2,44%` (mediana; `2,58%` actual) y `Tier 1 / APR 12,12%` (mediana del régimen; `13,29%` al `2T 2026`). A `2026-09`, el sistema permanece en `R2` sin retornar aún a expansión crediticia.

4. **Asimetría Territorial en Riesgo Comercial (`Clustering Jerárquico Ward K = 3`, `2008–2026`):**
   Dado que la mora comercial regional (`DCM90`, `15` regiones continuas, `0%` nulos) presenta baja cohesión nacional (`mediana r ≈ 0,37`), el agrupamiento Ward (`Silhouette = 0,399`) identifica tres perfiles territoriales diferenciados (con proyección fuera de ajuste de **Ñuble**, `2018+`):
   - **C0 — Núcleo Sincronizado (`10` regiones + proyección `NB` a distancia `1,12`):** Mediana actual `1,96%` (`-0,12 pp` vs. mediana histórica) y mayor acoplamiento al ciclo macro nacional. Seis regiones operan bajo su mediana y cuatro por sobre ella: **RM** (`1,69%`, operando en su percentil `95` histórico de `1,70%`, `+0,53 pp`), **O'Higgins** (`2,76%`, `+0,40 pp`), **Magallanes** (`1,97%`, `+0,30 pp`) y levemente **Aysén** (`+0,11 pp`). En paralelo, **Ñuble** (`2,81%`, `+0,39 pp` comparando `2025-09` a `2026-08` contra su mediana desde `2018-10`) se desacopló al alza en `2024–2026`.
   - **C1 — Deterioro Reciente (`CO`, `AR`, `TA`):** Concentra los focos críticos vigentes: **Coquimbo (`5,59%`, `+1,73 pp`)**, **La Araucanía (`3,26%`, `+0,62 pp`)** y **Tarapacá (`3,00%`, `+0,98 pp`)**, impulsados por factores locales y freno crediticio regional más que por el ciclo de `TPM`.
   - **C2 — Volatilidad Histórica Extrema (`AP`, `AT`):** Regiones con shocks históricos profundos (`p95 > 8%`) que hoy operan bajo su mediana histórica (`brecha -0,88` y `-0,98 pp`).

5. **Sistema de Alerta Temprana Walk-Forward (`+6` meses, `Zero Leakage`, `n = 59` OOS):**
   Evaluado en ventana expansiva con **embargo temporal estricto** (`t - 7` como último corte entrenable para predecir `t + 6`), el modelo parsimonioso **`Solo_Lider_lt90_Ridge`** (señal líder `<90d`, inercia `≥90d` y participación en tramo grave) supera a los benchmarks y modelos complejos en esta muestra:

   | Modelo | `MAE_OOS` (pp) | `MAE 2024–2026` (pp) | `RMSE_OOS` (pp) | `R²_OOS` | Acierto Direccional |
   | :--- | :---: | :---: | :---: | :---: | :---: |
   | **`Solo_Lider_lt90_Ridge` (Ganador)** | **7,96** | **4,58** | **10,84** | **0,720** | **94,9%** |
   | `Multiv_Huber` | 12,29 | 9,21 | 15,19 | 0,450 | 94,9% |
   | `Benchmark_AR_ge90_Ridge` (Ablación AR) | 13,04 | 6,46 | 18,32 | 0,199 | 83,1% |
   | `Naive_Persistencia` | 14,45 | 7,32 | 18,64 | 0,171 | — |
   | `Multiv_Ridge` | 17,04 | 9,79 | 22,30 | -0,186 | 89,8% |
   | `Multiv_RF_Acotado` | 18,73 | 10,77 | 24,38 | -0,418 | 81,4% |

   - Reduce el `MAE_OOS` en **`-44,9%`** frente a `Naive_Persistencia`, en **`-39,0%`** frente a la ablación autorregresiva pura (`Benchmark_AR_ge90_Ridge`) y en **`-35,2%`** frente a `Multiv_Huber`.
   - **Pronóstico operativo (`2026-09` a `2027-02`):** El escenario base proyecta variaciones interanuales nominales entre **`+1,03%` y `+6,15%`** (promedio `+3,7%`; cierre puntual `+1,6%` en febrero de 2027). Considerando el sesgo subestimador observado en `2024–2026` (`+2,3` a `+4,3 pp`) por cronificación de cartera, el avance efectivo rondaría **`+6%` a `+8%` nominal** (`~+2%` a `+5%` real bajo inflación de referencia `3%–4%`), resguardado por la banda empírica asimétrica de estrés (`P10 = -4,53 pp`, `P90 = +16,69 pp`).

---

## Estructura del Repositorio

```text
.
├── RIESGO_FINANCIERO.ipynb               # Notebook principal CRISP-DM (16 celdas de código, corte nov. 2026)
├── Radiografía del Riesgo Bancario en Chile (2008–2026).pdf # Informe ejecutivo en PDF
├── monitor_riesgo_bancario_chile.png     # Tablero ejecutivo integrado (4 paneles)
├── linkedin_01_paradoja_estructural.png  # Visual 1: Solvencia Tier 1 vs. Mora FSI
├── linkedin_02_regimenes_macro.png       # Visual 2: Regímenes sistémicos PCA + GMM (K = 3)
├── linkedin_03_cronificacion_mora.png    # Visual 3: Mora temprana (<90d) vs. cronificación (≥90d)
├── linkedin_04_mapa_territorial.png      # Visual 4: Mapa territorial de riesgo comercial (Ward K = 3)
├── linkedin_05_alerta_temprana.png       # Visual 5: Alerta temprana Walk-Forward (+6m) y banda P10–P90
├── requirements.txt                      # Dependencias con versiones exactas del entorno
├── .env.example                          # Plantilla para credencial personal de API SIETE (BCCh)
├── .gitignore                            # Exclusión de credenciales, borradores y temporales
└── README.md                             # Documentación del proyecto
```

---

## Rigor Metodológico y Auditoría de Datos

Antes de modelar, se auditó el catálogo completo (`714` series limpias) y se aplicaron controles explícitos sobre quiebres oficiales:
- **Separación estricta de frecuencias:** Capas independientes Mensual Macro-Financiera (`2009–2026`), Trimestral Estructural (`FSI + ECB`, `2003–2026`), Panel Comercial Regional (`2008–2026`) y Mora Personas (`2016–2026`), sin interpolación artificial.
- **Exclusión de quiebres metodológicos:** Se descartó `DCS90` (Consumo regional CMF) por caída simultánea en `14/15` regiones en `2024-10`, y `fsi_lcr_liquidez` del bloque continuo por un hueco de `11` años (`2008–2018`, transición Basilea III).
- **Corrección puntual sin fuga:** El salto anómalo de conteo de deudores en `2025-04` (`df_pers`) se corrigió únicamente con `ffill` (estrictamente solo-pasado), manteniendo intactos los montos morosos auditados por identidad contable (`0,0000%` de discrepancia).
- **Limitaciones transparentadas:** Selección del modelo ganador comparada sobre la misma ventana OOS (`n = 59` ventanas superpuestas a `+6m`, con errores autocorrelacionados), tamizaje *lead-lag* en muestra completa y ausencia de *vintages* en tiempo real (documentadas en detalle en el cierre del notebook y del informe PDF).

---

## Política de *Data Freeze* y Reproducibilidad

- **Corte congelado (*Data Freeze*):** Todos los outputs, tablas y gráficos guardados en [`RIESGO_FINANCIERO.ipynb`](RIESGO_FINANCIERO.ipynb) corresponden a la extracción congelada de **fines de noviembre de 2026** (TPM diaria al `2026-11-27`; BCCh mensual a `2026-09`/`2026-10`; CMF regional y personas a `2026-08`; FSI a `2026-04` `[2T 2026]`; ECB a `2026-07`), coincidente al decimal con el informe ejecutivo [`Radiografía del Riesgo Bancario en Chile (2008–2026).pdf`].
- **Credenciales personales (API SIETE):** El acceso a la API del Banco Central de Chile es gratuito, pero requiere registrarse para obtener credenciales personales en el [Portal oficial de Acceso a la API SIETE del BCCh](https://si3.bcentral.cl/estadisticas/Principal1/Web_Services/acceso_api.html). Por seguridad, el notebook publicado mantiene `token=""` sin credenciales embebidas.
- **Re-ejecución como monitor vivo:** Las llamadas `siete.cuadro()` fijan fecha de inicio (`desde=`) pero no fijan fecha de corte superior (`hasta=`). Además, el BCCh publica revisiones históricas (*vintages*) sobre series macroeconómicas. En consecuencia, **re-ejecutar el notebook en una fecha posterior descargará los datos más recientes del sistema bancario chileno**, operando como un monitor actualizado pero generando variaciones numéricas respecto al corte congelado de noviembre de 2026.
- **Hoja de ruta v2 (*Point-in-Time Reproducibility*):** En una próxima versión se incorporará almacenamiento local de *snapshots* en formato `.parquet` versionados por fecha de corte para garantizar reproducibilidad *point-in-time* independiente de revisiones futuras de la API, además de homologar las `66` series de bancos fusionados (`F022`) para medir concentración sistémica (`HHI`) e integrar cruces regionales con CMF/SII.

---

## Instalación y Uso Local

**Entorno verificado:** `Python 3.12.4` (versiones exactas de librerías en [`requirements.txt`](requirements.txt)).

1. Clonar el repositorio e instalar las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
2. **Solo lectura (sin credenciales ni ejecución):** para revisar los resultados congelados de **noviembre de 2026**, abre directamente [`RIESGO_FINANCIERO.ipynb`](RIESGO_FINANCIERO.ipynb) (renderizado en GitHub con todos sus gráficos y salidas intactas) o lee el resumen ejecutivo en [`Radiografía del Riesgo Bancario en Chile (2008–2026).pdf`](Radiografía del Riesgo Bancario en Chile (2008–2026).pdf).
3. **Re-ejecución como monitor actualizado:**
   - Solicita gratis tu credencial personal en el [Portal API SIETE del Banco Central de Chile](https://si3.bcentral.cl/estadisticas/Principal1/Web_Services/acceso_api.html).
   - Opcionalmente, guarda tu token en una variable de entorno local `BCCH_TOKEN` tomando como referencia [`.env.example`](.env.example) (`.env` está excluido en `.gitignore`).
   - En la primera celda de código de `RIESGO_FINANCIERO.ipynb`, pasa tu credencial (por ejemplo, `siete = bcchapi.Siete(token=os.getenv("BCCH_TOKEN"))` o tu token local sin subirlo a Git) y ejecuta las 16 celdas en secuencia (`1..16`).

---

**Autor:** Benjamín Huenupe Almonte — Ingeniería en Informática | Ciencia de Datos & Analítica Financiera  
**Fuentes oficiales:** Banco Central de Chile (API SIETE) y Comisión para el Mercado Financiero (CMF).