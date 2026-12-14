# Actividad Solar y Auroras Boreales: Análisis de Manchas Solares (2022–2024)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sofi-roca/bootcamp_heliofisica/blob/main/Proyecto_Final_Grupo_3_AstroGirls.ipynb)

Proyecto final desarrollado por el **Grupo 3 (*AstroGirls*)** en el marco del **Bootcamp de Heliofísica y Ciencia de Datos**. El estudio analiza la evolución diaria de las manchas solares entre **enero de 2022 y diciembre de 2024** (ascenso del Ciclo Solar 25) y su vínculo físico con las tormentas geomagnéticas y las auroras boreales.

---

## Motivación

* **Inspiración:** El trabajo nace a partir de las fotografías de auroras boreales de la astrofotógrafa chilena **Cari Letelier**, en particular su obra *"Dragón Ártico"* (nominada a *Astronomy Photographer of the Year*), capturada en **febrero de 2023** sobre Arctic Henge (Islandia) durante una tormenta geomagnética G2.
* **Punto madre (`2023-02`):** A partir de esa fecha clave, ampliamos la ventana de observación al trienio **2022–2024** para estudiar cómo se comportó el Sol antes y después de ese evento, rastreando incluso la región activa **AR 3229** responsable de las eyecciones del 24 y 25 de febrero de 2023.
* **Propósito:** Promover una ciencia accesible, diversa e inclusiva mediante datos abiertos y programación en Python.

---

## Objetivos del Proyecto

Analizar la evolución de las manchas solares entre enero de 2022 y diciembre de 2024 mediante Python[cite: 8]:

* **Identificar valores extremos y puntos significativos de la actividad solar** (máximo, mínimo, promedio del periodo y días con mayor variación diaria).
* **Analizar la tendencia de la actividad solar mediante el uso de medias móviles** (suavizado de 30 días).
* **Detectar periodos de aumento o disminución significativa de manchas solares**.
* **Visualizar imágenes solares reales en fechas clave del estudio** mediante la API de Helioviewer (SDO/HMI).

---

## Principales Hallazgos (2022–2024)

| Métrica | Valor | Fecha destacada | Observación física (SDO / Helioviewer) |
| :--- | :---: | :---: | :--- |
| **Máximo diario** | `290.0` | `2024-07-18` | Múltiples grupos de regiones activas distribuidos en ambos hemisferios solares. |
| **Mínimo diario** | `3.0` | `2022-06-08` | Disco solar prácticamente limpio, sin grupos de manchas prominentes. |
| **Promedio del periodo** | `121.17` | `2022-04-02` (`121.0`) | Actividad intermedia representativa con regiones activas bien definidas. |
| **Mayor aumento diario** | `+57.0` | `2023-11-21` (`153.0`) | Aparición repentina de actividad magnética respecto al día previo. |
| **Mayor disminución diario** | `-69.0` | `2024-04-26` (`142.0`) | Caída brusca en el conteo diario de manchas solares. |
| **Evento de referencia** | — | `2023-02-25` | Identificación de la región activa **AR 3229**, origen de las eyecciones vinculadas a la tormenta solar G2. |

---

## Metodología y Tecnologías

1. **Importación de bibliotecas:** `pandas`, `matplotlib`, `requests` y `PIL`.
2. **Obtención y limpieza de datos:** Descarga directa desde **SILSO**, estandarización de fechas (`pd.to_datetime`) y reemplazo de registros sin observación (`-1` $\rightarrow$ `NaN`).
3. **Análisis de series temporales:** Filtrado del rango `2022–2024`, cálculo de medias móviles (`.rolling()`), variaciones diarias (`.diff()`) y métricas resumen.
4. **Visualización e integración observacional:** Gráficos de evolución, tendencias y cambios bruscos en `matplotlib`, complementados con capturas solares en continuo (`SDO HMI continuum`) desde **Helioviewer**.

---

## Fuentes de Información

* **SILSO (Royal Observatory of Belgium):** Datos diarios de manchas solares — [sidc.be/SILSO](https://www.sidc.be/SILSO/)
* **NASA & Solar Dynamics Observatory (SDO):** Información sobre eventos solares e imágenes reales del Sol — [sdo.gsfc.nasa.gov](https://sdo.gsfc.nasa.gov/) | [helioviewer.org](https://www.helioviewer.org/)
* **NOAA Space Weather Prediction Center:** Información sobre tormentas y actividad geomagnética — [swpc.noaa.gov](https://www.swpc.noaa.gov/)

---

## Cómo ejecutar el cuaderno

1. Haz clic en el botón **Open In Colab** al inicio de este documento.
2. En el menú superior, selecciona **Entorno de ejecución > Ejecutar todas** (*Runtime > Run all*).
3. Si deseas guardar tus propios cambios, selecciona **Archivo > Guardar una copia en Drive**.

---

## 👩‍🚀 Integrantes — Grupo 3 (*AstroGirls*)

* **Sofía Roca Contreras**
* **Thiare Negrete Jara**
* **Javiera Castillo Rubio**
