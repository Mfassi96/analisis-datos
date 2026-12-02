# Trigo en Argentina: producción, geografía y riesgo de abastecimiento

Proyecto final de la Diplomatura en Datos Incluyeme -- Banco Macro

Análisis de la producción de trigo (total, pan y candeal) por provincia y departamento en Argentina durante las campañas 2019/20 a 2025/26, con foco en la estabilidad de la oferta, su concentración geográfica y el riesgo de abastecimiento de la materia prima para harina y panificación.

**Estado del proyecto:** tablero ejecutivo en Looker Studio configurado (nivel provincial y nacional con métricas estandarizadas en toneladas y rendimiento ponderado en `tn/ha`). Hecho: preparación y validación de datos, análisis de trigo candeal vs. total, relación superficie sembrada vs. cosechada, tablas departamentales y modelado en Looker Studio (`trigo_provincial`). Pendiente: enlace final del tablero publicado, cierre de las preguntas 1 y 5, análisis departamental de superficie no cosechada y conclusiones finales (ver sección 9). El mapa en QGIS queda pospuesto.

---

## 1. Objetivo y preguntas de negocio

**Pregunta central:** ¿qué tan estable y concentrada es la oferta de trigo en Argentina y dónde se ubica el riesgo de abastecimiento?

Preguntas guía (sugeridas por el docente):

| # | Pregunta | Estado |
|---|---|---|
| 1 | ¿Cómo cambió el uso del suelo en cuanto a cultivos y trigo (por departamento)? | Pendiente |
| 2 | ¿Cómo se compara la producción de trigo candeal y trigo total por provincia y departamento? | Hecho (país, provincia y departamento) |
| 3 | ¿Qué relación hay entre superficie sembrada y cosechada? ¿Qué provincias aprovechan más lo sembrado? | Provincia: hecho. Departamento: tabla lista (`pct_no_cosechado`), análisis pendiente |
| 4 | ¿Cuánto se produce de trigo candeal frente al total, y por provincia? | Hecho |
| 5 | ¿Cómo es el rendimiento del trigo frente al del conjunto de cultivos y cuánto representa de la producción total? | Pendiente |

---

## 2. Fuente de datos

| Campo | Detalle |
|---|---|
| Dataset | "Agricultura - Estimaciones agrícolas" |
| Origen | Dirección de Estimaciones Agrícolas, Secretaría de Agricultura, Ganadería y Pesca (Argentina) |
| Publicación | `datos.gob.ar`, licencia CC-BY-4.0 |
| Archivo de partida | `Estimaciones.csv`, descargado del portal de la Dirección de Estimaciones Agrícolas (`datosestimaciones.magyp.gob.ar`) |
| Cobertura del original | Campañas 1969/70 a 2025/26, por cultivo, provincia y departamento |
| Variables | Superficie sembrada (`ha`), superficie cosechada (`ha`), producción (`tn`), rendimiento (`kg/ha`) |

Las campañas recientes son **estimaciones** oficiales sujetas a revisión por la fuente.

> La licencia CC-BY-4.0 figura en la página del dataset en `datos.gob.ar`. No se verificaron términos adicionales en el portal de la Dirección de Estimaciones Agrícolas.

### Comparación entre las dos descargas

Se descargaron dos versiones del dataset y se compararon fila por fila:

| Archivo | Filas | Última campaña |
|---|---:|---|
| `estimaciones-agricolas-2026-03.csv` (`datos.gob.ar`, actualizado el 5/3/2026) | 160.499 | 2024/25 |
| `Estimaciones.csv` (portal de la Dirección de Estimaciones Agrícolas) | 163.760 | **2025/26** |

- En las 160.491 filas comunes, los valores de superficie sembrada, superficie cosechada, producción y rendimiento son **idénticos**.
- `Estimaciones.csv` tiene 82 filas adicionales (principalmente yerba mate y té) y es el único que incluye la campaña **2025/26**, por lo que se seleccionó como archivo de partida.
- La versión de `datos.gob.ar` incluye 8 filas sin provincia ni departamento asignados.

---

## 3. Registro de filas: recorte y control de calidad

> Todos los conteos corresponden a filas de datos (sin encabezado) y se verificaron comparando el archivo de trabajo contra el original fila por fila.

### 3.1 Resumen

| Etapa | Filas | Diferencia |
|---|---:|---:|
| Archivo original (`Estimaciones.csv`) | 163.760 | — |
| Archivo de trabajo (`estimaciones2020-2026.csv`) | 20.712 | **−143.048** (−87,4%) |
| Subconjunto de trigo usado en el análisis (filtrado en R) | 2.200 | −18.512 (filtrado lógico, sin borrado) |

Se conserva el **12,6%** de las filas del original. El archivo fuente permanece intacto en `1_fuentes_datos/`.

### 3.2 Criterio de recorte temporal

Se aplicó **un único criterio**: excluir campañas anteriores a 2019/20, conservando aquellas finalizadas en 2020 o después (`2019/20` a `2025/26`).

- Campañas en el original: **57**. Conservadas: **7**. Eliminadas: **50** (`1969/70` a `2018/19`).
- No se eliminó ninguna fila dentro de las campañas conservadas: las 20.712 filas del original de 2019/20 en adelante están completas en el archivo de trabajo.

### 3.3 Filas eliminadas por período

| Período (inicio de campaña) | Campañas eliminadas | Filas eliminadas |
|---|---:|---:|
| 1969 | 1 | 4.143 |
| 1970–1979 | 10 | 40.943 |
| 1980–1989 | 10 | 33.252 |
| 1990–1999 | 10 | 21.564 |
| 2000–2009 | 10 | 21.853 |
| 2010–2018 | 9 | 21.293 |
| **Total** | **50** | **143.048** |

### 3.4 Filas conservadas por campaña

| Campaña | Filas |
|---|---:|
| 2019/20 | 2.561 |
| 2020/21 | 2.740 |
| 2021/22 | 2.987 |
| 2022/23 | 3.004 |
| 2023/24 | 3.072 |
| 2024/25 | 3.161 |
| 2025/26 | 3.187 |
| **Total** | **20.712** |

### 3.5 Dimensiones que desaparecen como consecuencia del recorte

Estas cifras **forman parte** de las 143.048 filas excluidas por período (no son eliminaciones adicionales):

| Dimensión | Original | Trabajo | Sin datos desde 2019/20 |
|---|---:|---:|---:|
| Provincias | 23 | 15 | 8 |
| Departamentos | 509 | 330 | 179 |
| Cultivos | 41 | 28 | 13 |

- **Provincias sin registros recientes (8.483 filas):** Chubut, La Rioja, Mendoza, Neuquén, Río Negro, San Juan, Santa Cruz y Tierra del Fuego.
- **Cultivos sin registros recientes (37.317 filas):** ajo, banana, caña de azúcar, cebada cervecera, cebada forrajera, cebolla, jojoba, limón, mandarina, naranja, papa, pomelo y tung.

### 3.6 Integridad de los datos conservados

**No se eliminó ninguna fila por problemas de calidad.** El dataset original registra `0` valores nulos, `0` filas duplicadas (clave compuesta por provincia, departamento, cultivo y campaña) y `0` valores negativos. Los valores numéricos de las 20.712 filas conservadas son **idénticos** a los originales.

### 3.7 Codificación de caracteres en cultivos secundarios

Al exportar desde LibreOffice Calc, las vocales con tilde quedaron codificadas como ``. Este problema afecta únicamente a **3.088 filas** de cultivos ajenos al trigo: Maíz (2.106), Maní (422), Algodón (387), Té (106) y Cártamo (67). Los nombres pueden restaurarse mediante `cultivo_id` (`2` = Algodón, `8` = Cártamo, `19` = Maní, `27` = Té, `32` = Maíz). Esta corrección está pendiente para el análisis comparativo entre cultivos (preguntas 1 y 5) y no altera ningún cálculo de trigo.

---

## 4. Pipeline y pasos realizados

1. **Obtención de datos:** descarga de ambas versiones del dataset (sección 2).
2. **Auditoría de fuentes:** comparación fila por fila y verificación contra el diccionario oficial (11 campos).
3. **Recorte temporal:** filtrado manual en LibreOffice Calc de 163.760 a 20.712 filas (`2019/20`–`2025/26`), guardado en UTF-8 como `estimaciones2020-2026.csv` en `2__transformacion/`.
4. **Ingesta en R:** lectura con `read.csv()` verificando las 20.712 filas.
5. **Estandarización de columnas:** renombrado por posición (`provincia_id`, `provincia`, `dep_id`, `departamento`, `cultivo_id`, `cultivo`, `campania_id`, `campania`, `sup_sembrada_ha`, `sup_cosechada_ha`, `produccion_tn`, `rendimiento_kgha`) para evitar errores por caracteres dañados.
6. **Dimensión geográfica provincial:** generación de `dim_provincia.csv` con 15 provincias y código INDEC de 2 dígitos como texto (ej. `06`).
7. **Filtrado de trigo por `cultivo_id`:** selección de `28` (Trigo total) y `29` (Trigo candeal), obteniendo 2.200 filas (1.785 de trigo total y 415 de candeal).
8. **Serie nacional de trigo total:** cálculo de producción, rendimiento ponderado, variación interanual y porcentaje de superficie no cosechada por campaña.
9. **Desagregación trigo candeal vs. trigo pan:** cálculo por provincia y campaña de `pan_tn` (`total_tn - candeal_tn`). Control 2025/26: `27.886.449 t` totales, `411.083 t` de candeal y `27.475.366 t` de trigo pan.
10. **Aprovechamiento de superficie:** cruce de superficie sembrada vs. cosechada por provincia (acumulado de 7 campañas) y por provincia y campaña.
11. **Nivel departamental de trigo total:** construcción del código INDEC `depto_id` (`provincia_id * 1000 + dep_id`, 5 dígitos como texto) y cálculo de rendimiento y porcentaje no cosechado, asignando `NA` cuando la superficie es `0`. Controles: 1.785 filas, 269 departamentos históricos, 265 activos en 2025/26 y liderazgo de General López (Santa Fe) en 2025/26 con `1.212.287 t`.
12. **Nivel departamental de candeal vs. total:** unión por `depto_id` y `campania`. Controles: 1.785 filas, `2.222.136 t` acumuladas de candeal, 415 registros positivos, 100 departamentos con producción de candeal y validación de que el candeal nunca supera al total.
13. **Modelado para visualización:** generación de tres tablas base (`nacional`, `provincial` y `departamental`) en `3_tablero/` con métricas aditivas, asegurando consistencia exacta de totales (`134.377.249 t` acumuladas).

---

## 5. Archivos generados y diccionario de datos

Todos los archivos de `2__transformacion/` están codificados en UTF-8 y separados por comas, generados mediante los scripts de `proceso/` (sección 8).

| Archivo | Contenido | Filas |
|---|---|---:|
| `estimaciones2020-2026.csv` | Base de trabajo con todos los cultivos (`2019/20`–`2025/26`) | 20.712 |
| `dim_provincia.csv` | Catálogo de provincias con `provincia_id` (texto de 2 dígitos) | 15 |
| `trigo_candeal_vs_total_provincial.csv` | Producción total, candeal, trigo pan (`pan_tn`) y `pct_candeal` por provincia y campaña | 96 |
| `trigo_candeal_vs_total_nacional.csv` | Evolución nacional por campaña de trigo total, candeal, trigo pan y `pct_candeal` | 7 |
| `trigo_sembrada_vs_cosechada_provincial.csv` | Acumulado de 7 campañas por provincia: superficie sembrada, cosechada, no cosechada y porcentaje | 14 |
| `trigo_sembrada_vs_cosechada_campania.csv` | Superficie sembrada, cosechada, no cosechada y porcentaje por provincia y campaña | 96 |
| `trigo_sembrada_vs_cosechada_nacional.csv` | Superficie sembrada, cosechada, no cosechada y porcentaje a nivel nacional por campaña | 7 |
| `trigo_total_departamental.csv` | Trigo total por departamento y campaña con código INDEC `depto_id` | 1.785 |
| `trigo_candeal_vs_total_departamental.csv` | Desglose de total, candeal, trigo pan y `pct_candeal` por departamento y campaña | 1.785 |

**Notas metodológicas:**
- Las tablas provinciales por campaña tienen **96 filas** (14 provincias × 7 campañas, menos 2 registros porque Formosa no registró trigo en `2019/20` ni `2020/21`).
- `pan_tn` (`total_tn - candeal_tn`) es una métrica derivada analíticamente para aislar la oferta destinada a panificación.
- `no_cosechada_ha` (`sup_sembrada_ha - sup_cosechada_ha`) mide la brecha entre área implantada y cosechada sin atribuir causalidad (clima, pastoreo o abandono).

### 5.1 Diccionario de datos (`2__transformacion/`)

#### Convenciones generales

| Convención | Detalle |
|---|---|
| Formato | CSV en UTF-8, separado por comas, textos entre comillas |
| Unidades base | Producción en toneladas (`tn`), superficie en hectáreas (`ha`), rendimiento en `kg/ha` (en R) y `tn/ha` (en Looker Studio) |
| Porcentajes | En CSV: escala `0` a `100` (`2,7` = 2,7%). En Looker Studio: formato `Porcentaje` calculado dinámicamente |
| `campania` | Texto del ciclo agrícola (`2019/20` indica siembra en 2019 y cosecha hasta inicios de 2020) |
| Toponimia | Mayúsculas sin tildes según fuente oficial (ej. `CORDOBA`) |
| Claves geográficas | `provincia_id` (2 dígitos) y `depto_id` (5 dígitos) almacenados como texto para preservar ceros iniciales |
| Códigos de trigo | `cultivo_id = 28` (Trigo total), `cultivo_id = 29` (Trigo candeal) |

#### Detalle por tabla de transformación

- **`estimaciones2020-2026.csv`:** contiene `provincia_id` (entero), `provincia` (texto), `dep_id` (entero de 3 dígitos), `departamento` (texto), `cultivo_id` (entero), `cultivo` (texto), `campania_id` (entero), `campania` (texto), `sup_sembrada_ha` (entero), `sup_cosechada_ha` (entero), `produccion_tn` (entero) y `rendimiento_kgha` (entero).
- **`dim_provincia.csv`:** contiene `provincia_id` (texto de 2 dígitos, ej. `06`) y `provincia` (texto, ej. `BUENOS AIRES`).
- **`trigo_candeal_vs_total_provincial.csv` / `_nacional.csv` / `_departamental.csv`:** incluyen las claves geográficas/temporales más `total_tn`, `candeal_tn`, `pan_tn` (`total_tn - candeal_tn`) y `pct_candeal` (`candeal_tn / total_tn * 100`). En la tabla departamental se incorpora `depto_id` (`provincia_id * 1000 + dep_id`).
- **`trigo_sembrada_vs_cosechada_provincial.csv` / `_campania.csv` / `_nacional.csv`:** incluyen claves geográficas/temporales más `sup_sembrada_ha`, `sup_cosechada_ha`, `no_cosechada_ha` (`sup_sembrada_ha - sup_cosechada_ha`) y `pct_no_cosechado` (`no_cosechada_ha / sup_sembrada_ha * 100`).
- **`trigo_total_departamental.csv`:** desglose de trigo total (`cultivo_id = 28`) con `depto_id`, `provincia`, `departamento`, `campania`, `sup_sembrada_ha`, `sup_cosechada_ha`, `produccion_tn`, `rendimiento_kgha` (`NA` si `sup_cosechada_ha == 0`, 6 filas) y `pct_no_cosechado` (`NA` si `sup_sembrada_ha == 0`, 3 filas).

---

### 5.2 Tablas para el tablero (`3_tablero/`) y diccionario en Looker Studio

El script `06_preparar_tablero.R` genera tres tablas con medidas **estrictamente sumables** para evitar sesgos de promedio al filtrar en Looker Studio:

| Archivo | Granularidad | Filas |
|---|---|---:|
| `tablero_nacional_campania.csv` | País × campaña | 7 |
| `tablero_provincial_campania.csv` | Provincia × campaña (fuente `trigo_provincial` en Looker Studio) | 96 |
| `tablero_departamental_campania.csv` | Departamento × campaña | 1.785 |

**Controles de integridad:** las tres tablas suman exactamente `45.772.168 ha` sembradas, `43.869.667 ha` cosechadas (`1.902.501 ha` no cosechadas), `134.377.249 t` de trigo total, `2.222.136 t` de candeal y `132.155.113 t` de trigo pan.

#### Diccionario de datos actualizado en Looker Studio (`trigo_provincial`)

Estructura completa de campos configurados en la fuente insertada `trigo_provincial` (10 dimensiones y 5 métricas), estandarizando las unidades de producción y rendimiento en toneladas (`tn` y `tn/ha`):

##### Dimensiones (10)

| Campo | Tipo en Looker Studio | Agregación | Descripción |
|---|---|---|---|
| `campania` | Texto | Ninguna | Campaña agrícola analizada (`2019/20` a `2025/26`). |
| `provincia` | Texto | Ninguna | Nombre de la provincia en mayúsculas y sin tildes según fuente. |
| `provincia_arg` | Subdivisión del país (primer nivel) (`fx`) | Ninguna | Campo calculado geográfico para el mapeo de provincias argentinas. |
| `provincias_delimitadas` | Subdivisión del país (primer nivel) (`fx`) | Ninguna | Campo calculado geográfico para delimitación y filtrado de provincias en mapas. |
| `sup_sembrada_ha` | Número | Total | Superficie sembrada con trigo total, expresada en hectáreas (`ha`). |
| `sup_cosechada_ha` | Número | Total | Superficie efectivamente cosechada, expresada en hectáreas (`ha`). |
| `no_cosechada_ha` | Número | Total | Superficie sembrada no cosechada (`sup_sembrada_ha - sup_cosechada_ha`), en hectáreas (`ha`). |
| `pan_tn` | Número | Total | Volumen derivado de trigo pan (`total_tn - candeal_tn`), en toneladas (`tn`). |
| `candeal_tn` | Número | Total | Volumen de producción de trigo candeal, en toneladas (`tn`). |
| `total_tn` | Número | Total | Producción total de trigo (incluye trigo pan y candeal), en toneladas (`tn`). |

##### Métricas (5)

| Campo | Tipo en Looker Studio | Agregación | Fórmula / Descripción |
|---|---|---|---|
| `rendimiento tn/ha` | Número (`fx`) | Automática | Rendimiento ponderado en toneladas por hectárea: `SUM(total_tn) / SUM(sup_cosechada_ha)`. |
| `rendimiento_kgha` | Número (`fx`) | Automática | Rendimiento en kilogramos por hectárea (`SUM(total_tn) / SUM(sup_cosechada_ha) * 1000`), conservado como referencia técnica. |
| `pct_candeal` | Porcentaje (`fx`) | Automática | Participación porcentual del candeal sobre el trigo total: `SUM(candeal_tn) / SUM(total_tn)`. |
| `pct_no_cosechado` | Porcentaje (`fx`) | Automática | Proporción de superficie no cosechada sobre la sembrada: `SUM(no_cosechada_ha) / SUM(sup_sembrada_ha)`. |
| `Record Count` | Número | Automática | Conteo de registros en la fuente de datos. |

> **Nota de carga en Looker Studio:** al subir archivos CSV a un conjunto existente, Looker Studio anexa filas en lugar de sobrescribirlas; ante cualquier regeneración de tablas debe crearse una fuente nueva para evitar duplicaciones.

---

## 6. Resultados obtenidos

### 6.1 Serie nacional de trigo total

| Campaña | Sembrada (ha) | Producción (t) | Rendimiento (kg/ha) | Rendimiento (tn/ha) | Var. interanual | No cosechado |
|---|---:|---:|---:|---:|---:|---:|
| 2019/20 | 6.951.171 | 19.776.942 | 2.938,7 | 2,94 | — | 3,2% |
| 2020/21 | 6.729.898 | 17.644.277 | 2.759,5 | 2,76 | −10,8% | 5,0% |
| 2021/22 | 6.751.729 | 22.150.287 | 3.382,5 | 3,38 | +25,5% | 3,0% |
| 2022/23 | 5.907.287 | 12.555.860 | 2.287,6 | 2,29 | −43,3% | 7,1% |
| 2023/24 | 5.916.678 | 15.853.154 | 2.843,4 | 2,84 | +26,3% | 5,8% |
| 2024/25 | 6.550.169 | 18.510.280 | 2.919,0 | 2,92 | +16,8% | 3,2% |
| 2025/26 | 6.965.236 | 27.886.449 | 4.105,9 | 4,11 | +50,7% | 2,5% |

La superficie sembrada muestra relativa estabilidad (entre `5,9` y `7,0` millones de hectáreas), mientras que el volumen producido oscila fuertemente (entre `12,6` y `27,9` millones de toneladas). Esto demuestra que la volatilidad de la oferta responde principalmente a variaciones en el **rendimiento por hectárea**.

### 6.2 Trigo candeal vs. total

- El trigo candeal representa un nicho marginal: entre **0,79% y 2,70%** de la producción nacional.

| Campaña | Candeal (t) | % del total |
|---|---:|---:|
| 2019/20 | 156.421 | 0,79% |
| 2020/21 | 477.129 | 2,70% |
| 2021/22 | 295.776 | 1,34% |
| 2022/23 | 228.803 | 1,82% |
| 2023/24 | 302.966 | 1,91% |
| 2024/25 | 349.958 | 1,89% |
| 2025/26 | 411.083 | 1,47% |

- En 2025/26 solo 9 provincias registran candeal. **Buenos Aires concentra el 86,9%** (`357.085 t`), impulsada por condiciones agroclimáticas favorables y cercanía a la industria fideera, aunque equivale apenas al `3,2%` de su producción triguera total.
- **San Luis (`45,8%`)** y **Salta (`10,9%`)** exhiben la mayor especialización relativa en candeal, pero sobre volúmenes reducidos. Chaco, Corrientes, Formosa, Jujuy y Santa Fe no registran producción de candeal.
- **Trigo pan derivado en 2025/26:** `27.475.366 t`.

### 6.3 Superficie sembrada vs. cosechada

- Acumulado de las 7 campañas: **45.772.168 ha** sembradas y **43.869.667 ha** cosechadas (`1.902.501 ha` sin cosechar, equivalente al **4,2%**).
- **Mayor aprovechamiento entre grandes productoras:** Buenos Aires (`2,2%` no cosechado) y Entre Ríos (`2,6%`), seguidas por Santa Fe y La Pampa (`4,1%`).
- **Menor aprovechamiento:** Córdoba (`7,4%`), Chaco (`7,6%`) y Santiago del Estero (`9,2%`). San Luis alcanza `23,9%` sobre una base implantada pequeña.
- **Impacto climático por campaña:** el máximo nacional de `2022/23` (`7,1%` no cosechado) fue traccionado por Santiago del Estero (`29,1%`), Santa Fe (`10,0%`) y Buenos Aires (`5,4%`).

### 6.4 Trigo total por departamento (campaña 2025/26)

| Departamento | Provincia | `depto_id` | Producción (t) | Rendimiento (kg/ha) | No cosechado |
|---|---|---|---:|---:|---:|
| General López | Santa Fe | 82042 | 1.212.287 | 5.800 | 1,6% |
| Unión | Córdoba | 14182 | 1.108.425 | 6.099 | 5,5% |
| San Justo | Córdoba | 14140 | 912.300 | 4.198 | 13,2% |
| Marcos Juárez | Córdoba | 14063 | 823.225 | 6.500 | 2,5% |
| Castellanos | Santa Fe | 82021 | 671.040 | 4.800 | 0,4% |

- **Alta concentración territorial:** de los 265 departamentos productores en 2025/26, **30 concentran el 50%** de la cosecha y **77 explican el 80%**.
- Los cinco departamentos líderes pertenecen a Santa Fe y Córdoba; dentro de ellos, San Justo muestra mayor vulnerabilidad operativa (`13,2%` no cosechado y menor rinde).

### 6.5 Trigo candeal por departamento (campaña 2025/26)

| Departamento | Provincia | Candeal 2025/26 (t) | % del trigo departamental |
|---|---|---:|---:|
| Coronel Dorrego | Buenos Aires | 73.361 | 14,7% |
| Tres Arroyos | Buenos Aires | 64.825 | 10,9% |
| Coronel Pringles | Buenos Aires | 50.559 | 14,5% |
| Adolfo Gonzales Chaves | Buenos Aires | 19.139 | 7,3% |
| Ayacucho | San Luis | 15.040 | 54,7% |

- **Concentración extrema:** solo 70 departamentos produjeron candeal en 2025/26; **4 departamentos concentran la mitad** del volumen nacional y **16 explican el 80%**.
- Coronel Dorrego lidera el acumulado histórico de las 7 campañas (`555.901 t`), seguido por Tres Arroyos (`238.469 t`) y Coronel Pringles (`230.981 t`). Anta (Salta, `104.371 t`) es el único departamento fuera de Buenos Aires en el top 5 acumulado.

---

## 7. Decisiones metodológicas y supuestos

- **Trigo total como universo base:** el total oficial ya incluye al candeal (verificado en las 415 filas coincidentes donde `candeal_tn <= total_tn`).
- **Trigo pan derivado (`total_tn - candeal_tn`):** diferencia funcional entre *Triticum aestivum* (harina panadera) y *Triticum durum* (sémola y pastas).
- **Identificadores INDEC como texto:** `provincia_id` (2 dígitos) y `depto_id` (5 dígitos) preservan ceros a la izquierda para compatibilidad con sistemas GIS.
- **Filtrado por `cultivo_id`:** evita pérdidas de registros por problemas de codificación de tildes.
- **Exclusión de subtotales:** en análisis multisectoriales (preguntas 1 y 5) se excluyen subcategorías contenidas (`Trigo candeal`, `Soja 1ra`, `Soja 2da`, `Poroto alubia`, `negro` y `otros`) para evitar doble contabilización de superficie.
- **Tratamiento de ceros:** asignación de `NA` en rendimiento y porcentaje no cosechado cuando el denominador es `0`.
- **Métricas ponderadas y unificadas en Looker Studio:** las tablas exportadas contienen únicamente variables aditivas; los ratios se calculan dinámicamente (`SUM(total_tn) / SUM(sup_cosechada_ha)`) y se expresan en toneladas (`tn` y `tn/ha`) para mantener coherencia visual entre volumen y rendimiento.

---

## 8. Estructura del repositorio

```text
proyecto_analisis-trigo/
├── 1_fuentes_datos/        archivos originales sin modificar
│   ├── Estimaciones.csv
│   └── estimaciones-agricolas-2026-03.csv
├── 2__transformacion/      datos de trabajo y tablas transformadas (sección 5.1)
│   ├── dim_provincia.csv
│   ├── estimaciones2020-2026.csv
│   ├── trigo_candeal_vs_total_departamental.csv
│   ├── trigo_candeal_vs_total_nacional.csv
│   ├── trigo_candeal_vs_total_provincial.csv
│   ├── trigo_sembrada_vs_cosechada_campania.csv
│   ├── trigo_sembrada_vs_cosechada_nacional.csv
│   ├── trigo_sembrada_vs_cosechada_provincial.csv
│   └── trigo_total_departamental.csv
├── 3_tablero/              tablas aditivas para Looker Studio (sección 5.2)
│   ├── tablero_departamental_campania.csv
│   ├── tablero_nacional_campania.csv
│   └── tablero_provincial_campania.csv
├── proceso/                scripts de R reproducibles (ejecución secuencial)
│   ├── 01_dim_provincia.R
│   ├── 02_candeal_vs_total.R
│   ├── 03_sembrada_vs_cosechada.R
│   ├── 04_trigo_departamental.R
│   ├── 05_candeal_departamental.R
│   └── 06_preparar_tablero.R
└── readme.md
```

**Ejecución reproducible:** cada script de `proceso/` es autocontenido, lee `estimaciones2020-2026.csv` desde la ruta definida en la variable `proyecto` y ejecuta aserciones de control de filas antes de exportar.

| Script | Función principal | Archivos generados |
|---|---|---|
| `01_dim_provincia.R` | Genera catálogo de 15 provincias con código INDEC de 2 dígitos | `dim_provincia.csv` |
| `02_candeal_vs_total.R` | Filtra trigo (`28` y `29`) y calcula candeal, total y trigo pan | `trigo_candeal_vs_total_provincial.csv`, `..._nacional.csv` |
| `03_sembrada_vs_cosechada.R` | Calcula brecha entre superficie sembrada y cosechada | `trigo_sembrada_vs_cosechada_provincial.csv`, `..._campania.csv`, `..._nacional.csv` |
| `04_trigo_departamental.R` | Agrega trigo total por departamento y campaña con `depto_id` | `trigo_total_departamental.csv` |
| `05_candeal_departamental.R` | Calcula candeal, pan y `pct_candeal` por departamento y campaña | `trigo_candeal_vs_total_departamental.csv` |
| `06_preparar_tablero.R` | Exporta tablas aditivas por campaña para Looker Studio | `tablero_nacional_campania.csv`, `..._provincial_campania.csv`, `..._departamental_campania.csv` |

---


## 9. Limitaciones

- **Ventana temporal acotada:** 7 campañas permiten caracterizar la coyuntura reciente, pero no establecer tendencias estructurales de largo plazo.
- **Alcance de la cadena de valor:** los datos cubren únicamente producción primaria (siembra, cosecha y rinde); no incluyen molienda, precios, exportaciones ni consumo interno.
- **Carácter preliminar:** las últimas campañas son estimaciones sujetas a ajustes oficiales.
- **Ausencia de causalidad climática/productiva:** la superficie no cosechada refleja una diferencia estadística entre variables, sin especificar el motivo agronómico.

---

## 10. Licencia y atribución

Datos originales: Dirección de Estimaciones Agrícolas, Secretaría de Agricultura, Ganadería y Pesca (Argentina), bajo licencia **CC-BY-4.0**. Las tablas en `2__transformacion/` y `3_tablero/` son productos derivados elaborados por el autor.
