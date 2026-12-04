<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ffc8dd,50:ffafcc,100:cdb4db&height=200&section=header&text=Data%20Mining%20%E2%9C%A8&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Miner%C3%ADa%20de%20Datos%20%E2%80%A2%20Kamila%20Santos&descAlignY=58&descSize=18" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Quicksand&weight=600&size=22&pause=1000&color=FF85A2&center=true&vCenter=true&width=600&lines=%F0%9F%8C%B8+Tareas%2C+clases+y+competencias+de+Kaggle;%F0%9F%92%96+Limpieza%2C+patrones%2C+grafos+y+clusters;%F0%9F%8E%80+Hecho+con+Python+y+mucho+caf%C3%A9" alt="Typing SVG" />

<br/>

![Python](https://img.shields.io/badge/Python-3-ffafcc?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-cdb4db?style=for-the-badge&logo=jupyter&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-Competencias-ffc8dd?style=for-the-badge&logo=kaggle&logoColor=white)

</div>

---

## 🌷 Sobre este repo

Aquí guardo todo lo que hice en la materia de **Minería de Datos** 💻✨: tareas, trabajos en clase y competencias de Kaggle. Todo está hecho en notebooks de Jupyter con Python y organizado por parciales.

<table>
  <tr>
    <td align="center" width="25%">🧼<br/><b>Parcial 1</b><br/><sub>Limpieza de datos, estadística descriptiva y geometría de datos con Titanic y Google Play Store</sub></td>
    <td align="center" width="25%">🧊<br/><b>Parcial 2</b><br/><sub>Espacios multidimensionales, reglas de asociación, data warehouses, OLAP y feature engineering</sub></td>
    <td align="center" width="25%">🕸️<br/><b>Parcial 3</b><br/><sub>Grafos (vuelos, recomendación, multiplex, influencers) y clusterización</sub></td>
    <td align="center" width="25%">🏆<br/><b>Kaggle</b><br/><sub>Warehouse con datos de TikTok y la "Operación Cazadores de Bots"</sub></td>
  </tr>
</table>

---

## 📚 Temas vistos en clase

<details open>
<summary><b>🌸 Parcial 1: Preparación y exploración de datos</b></summary>
<br/>

- 🧮 Media y desviación estándar a mano vs. NumPy (vectorización)
- 🔍 Análisis exploratorio con pandas: `groupby`, `value_counts`, cuartiles
- 📈 Medidas de forma: sesgo (skewness) y curtosis
- 🧹 Limpieza: duplicados, valores nulos, imputación con mediana y parseo de texto
- 📏 Escalamiento Min-Max y Z-score, y cómo la escala afecta las distancias
- ✂️ Discretización con `pd.cut` y `pd.qcut`
- 🪄 Transformaciones no lineales (logaritmo, `log1p`) para datos asimétricos
- 🧊 Tensores y reducción de dimensionalidad

</details>

<details open>
<summary><b>💜 Parcial 2: Modelos multidimensionales y patrones</b></summary>
<br/>

- 🧭 Modelo multidimensional y matrices de características
- 📐 Distancia Euclidiana vs. Manhattan y la maldición de la dimensionalidad
- 🛒 Reglas de asociación (Apriori): soporte, confianza y lift
- ➡️ Dirección de las reglas y minería sujeta a restricciones (utilidad, margen)
- 🏛️ Data Warehouses: proceso ETL y esquema de estrella (hechos y dimensiones)
- 🎲 Operaciones OLAP: roll-up, drill-down, slice, dice y pivot
- 🔧 Feature engineering: encoding de variables categóricas y ordinales

</details>

<details open>
<summary><b>💗 Parcial 3: Grafos y clusterización</b></summary>
<br/>

- 🗺️ Representación de grafos: matriz de adyacencia vs. lista de aristas
- ✈️ Grafos dirigidos y ponderados (rutas de vuelos)
- 🛍️ Grafos bipartitos y sistemas de recomendación
- 🕵️‍♀️ Grafos multiplex/multicapa para detectar anillos de fraude
- ⭐ Métricas de centralidad (degree, in-degree y PageRank)
- 📍 Clusterización con K-Means (ubicación de CEDIS en Baja California)
- 🫧 Gaussian Mixture Models (GMM)

</details>

<details open>
<summary><b>🎀 Kaggle</b></summary>
<br/>

- 🧽 Limpieza y auditoría de datos crudos (CSV + JSON)
- 🏗️ Modelado tipo warehouse para preparar features
- 🤖 Clasificación con Regresión Logística, pipelines y validación cruzada (`StratifiedKFold`)

</details>

---

## 🗂️ Estructura de archivos

```
📁 MineriaDeDatos/
├── 🌸 Parcial 1/
│   ├── 📝 Tarea/
│   │   ├── 02-DirtyWork.ipynb
│   │   ├── 03-Interrogatorio.ipynb
│   │   ├── 04-sumarizacion.ipynb
│   │   ├── 05-DataGeometry_2.ipynb
│   │   ├── 05-Quirofano.ipynb
│   │   ├── 06-DataGeometry-2.ipynb
│   │   └── 07-Parser.ipynb
│   └── 🏫 Trabajo-En-Clase/
│       ├── 05-DataGeometry_1.ipynb
│       ├── 06-DataGeometry-1.ipynb
│       ├── 06-Tensores.ipynb
│       └── playstore_limpio.csv
├── 💜 Parcial 2/
│   ├── 📝 Tarea/
│   │   ├── 01-Association_rules_spotify.ipynb
│   │   ├── 01-Scouting.ipynb
│   │   ├── 02-DataWarehouse_homework.ipynb
│   │   ├── 03-Constraints_workclass.ipynb
│   │   ├── dimensionalidad.ipynb
│   │   └── Modelo Multidimensional, Kamila.pdf
│   └── 🏫 Trabajo-en-clase/
│       ├── 01-Asco_rules_classwork.ipynb
│       ├── 01-MultidimensionaModel.ipynb
│       ├── 02-Assoc_rules_direction_classwork.ipynb
│       ├── 02-DataWarehouses.ipynb
│       ├── 03-Constraints_class.ipynb
│       ├── 03-OLAP_operations_exercise.ipynb
│       ├── 04-Feat_eng_workclass.ipynb
│       └── Presentación Jerarquía de operaciones simple colorido.pdf
├── 💗 Parcial 3/
│   ├── 📝 Tarea/
│   │   └── Influencer/            ⭐ centralidad en red de influencers
│   └── 🏫 TrabajoEnClase/
│       ├── Clusterizacion/        🫧 Gaussian Mixture Models
│       ├── Grafo-Multiplex/       🕵️ detección de troll farm
│       ├── GrafoBipatido/         🛍️ recomendación e-commerce
│       ├── Grafos/                ✈️ red de vuelos
│       ├── Logistica/             📍 K-Means para CEDIS en Baja California
│       └── ArchivoX.ipynb
├── 🎀 kaggle/
│   ├── notebooks/                 warehouse.ipynb + submission
│   └── tiktok/                    train / test / sample_submission
├── 🎀 kaggleDos/
│   ├── operacion-cazadores-de-bots-etapa-1-limpieza-y-auditoria/
│   ├── competencia-2.ipynb
│   ├── encoding.ipynb
│   ├── caja_negra_p2.py
│   └── train_p2.csv / test_p2.csv / submission_p2.csv
├── test_entorno.ipynb
└── README.md
```

---

## 💻 Lenguaje

<div align="center">

<img src="https://skillicons.dev/icons?i=python" height="55"/>

**Python 3** en notebooks de **Jupyter** (`.ipynb`)

</div>

---

## 🧸 Librerías utilizadas

<div align="center">

![pandas](https://img.shields.io/badge/pandas-ffafcc?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-cdb4db?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-ffc8dd?style=flat-square&logo=plotly&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ffafcc?style=flat-square&logo=scikitlearn&logoColor=white)
![mlxtend](https://img.shields.io/badge/mlxtend-cdb4db?style=flat-square&logo=python&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-ffc8dd?style=flat-square&logo=python&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-ffafcc?style=flat-square&logo=scipy&logoColor=white)

</div>

| | Librería | ¿Para qué la usé? |
|:-:|---|---|
| 🐼 | `pandas` | Cargar, limpiar y manipular datos |
| 🔢 | `numpy` | Operaciones numéricas y vectorizadas |
| 🎨 | `matplotlib` | Gráficas y visualización de grafos |
| 🤖 | `scikit-learn` | Escalamiento, K-Means, Gaussian Mixture, Regresión Logística, pipelines y validación cruzada |
| 🛒 | `mlxtend` | Reglas de asociación (Apriori) |
| 🕸️ | `networkx` | Construir y analizar grafos |
| 🧪 | `scipy` | Optimización (`linear_sum_assignment`) en el análisis de dimensionalidad |
| 🐍 | `json`, `random`, `math`, `os`, `sys`, `warnings` | Librería estándar de Python |

---

## 🪄 Cómo reproducir los notebooks

**1. 🌸 Clona el repo**

```bash
git clone https://github.com/KamiChips/Data-Mining.git
cd Data-Mining
```

**2. 💜 Instala las librerías** (necesitas Python 3)

```bash
pip install pandas numpy matplotlib scikit-learn mlxtend networkx scipy jupyter
```

**3. 💗 Abre Jupyter**

```bash
jupyter notebook
```

**4. 🎀 Corre el notebook que quieras**, de arriba hacia abajo con *Kernel → Restart & Run All*.

> [!TIP]
> 💡 Abre cada notebook desde su propia carpeta. Los CSV y JSON se leen con rutas relativas (por ejemplo `vuelos_10k.csv` está junto a `vuelos.ipynb`). Algunos notebooks del Parcial 1 descargan el dataset del Titanic desde internet, así que necesitas conexión.

---

## 🌺 Autora

<div align="center">

### Kamila Santos 💕

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kamila%20Santos-ffafcc?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kamila-santos-34aa2a296)
[![GitHub](https://img.shields.io/badge/GitHub-KamiChips-cdb4db?style=for-the-badge&logo=github&logoColor=white)](https://github.com/KamiChips)

<sub>Hecho con 💖, Python y muchos notebooks</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:cdb4db,50:ffafcc,100:ffc8dd&height=120&section=footer" width="100%"/>

</div>
