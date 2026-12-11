# Análisis de sismicidad en México con K-Means

**Instituto Politécnico Nacional · Escuela Superior de Cómputo (ESCOM)**
Unidad de aprendizaje: Desarrollo de aplicaciones para el análisis de datos
Proyecto final · diciembre de 2026

**Integrantes:** Pérez Valencia Nadia Paola · *[agrega aquí a los demás integrantes]*
**Profesor:** *[nombre del profesor]* · **Grupo:** *[grupo]*

---

## Descripción

Este proyecto analiza el catálogo de sismos del **Servicio Sismológico Nacional (SSN)** de México, del 12 de diciembre de 2015 al 12 de diciembre de 2025 (283,799 registros leídos y 283,405 después de la limpieza), y responde dos preguntas:

1. ¿Cómo se reparten los sismos según su magnitud (leves, moderados o fuertes) y a lo largo de los años?
2. ¿Se pueden agrupar los sismos en **zonas sísmicas** a partir de dónde ocurren (latitud, longitud y profundidad)?

Para la segunda pregunta se usa **K-Means**, un algoritmo de agrupamiento no supervisado que encuentra grupos de sismos parecidos sin necesitar etiquetas previas.

El análisis es **descriptivo**: muestra *dónde ha ocurrido* la actividad sísmica, no predice *cuándo* ocurrirá un sismo.

El código está escrito en Python con programación orientada a objetos (cinco clases) y sigue la metodología **CRISP-DM**.

## Contenido del repositorio

```
proyecto-sismos/
├── proyecto_sismos.ipynb                    # Notebook con el código y la documentación completa
├── data/
│   └── SSNMX_catalogo_20151212_20251212.csv # Catálogo del SSN (≈ 31 MB)
├── resultados/                              # Se crea al ejecutar el notebook (gráficas y tablas)
└── README.md
```

> El código de la implementación vive en `proyecto_sismos.ipynb`. Es la versión narrada del proyecto: cada etapa explica qué se hace, por qué se hace y cómo leer el resultado.

## Requisitos

- **Python 3.9 o superior**
- Las librerías:

| Librería | Para qué se usa |
|---|---|
| `pandas` | Leer el CSV y manejar los datos como tablas |
| `numpy` | Arreglos numéricos, categorización y conteos |
| `scikit-learn` | `KMeans`, `StandardScaler` y `silhouette_score` |
| `matplotlib` | Gráficas |
| `notebook` (o `jupyterlab`) | Abrir y ejecutar el notebook |
| `ipython` | Mostrar las imágenes dentro del notebook |

## Instalación

1. **Clona el repositorio** (o descarga el ZIP desde GitHub con *Code → Download ZIP*):

   ```bash
   git clone https://github.com/TU_USUARIO/proyecto-sismos.git
   cd proyecto-sismos
   ```

2. **(Recomendado) Crea un entorno virtual:**

   ```bash
   python -m venv venv
   ```

   Actívalo:

   - Windows (CMD o PowerShell): `venv\Scripts\activate`
   - Git Bash en Windows: `source venv/Scripts/activate`
   - Linux o macOS: `source venv/bin/activate`

3. **Instala las dependencias:**

   ```bash
   pip install pandas numpy scikit-learn matplotlib notebook ipython
   ```

## Cómo usarlo

1. Abre Jupyter desde la carpeta del proyecto:

   ```bash
   jupyter notebook
   ```

2. Abre `proyecto_sismos.ipynb`.
3. Verifica los parámetros de la sección 1 (son tres variables que puedes editar):

   ```python
   RUTA_CSV = "data/SSNMX_catalogo_20151212_20251212.csv"   # catálogo del SSN en CSV
   CARPETA_SALIDA = "resultados"                            # dónde se guardan gráficas y tablas
   K = None                                                 # número de zonas; None = elegir el de mayor silhouette
   ```

4. Ejecuta todas las celdas en orden: **Kernel → Restart & Run All**. El análisis completo puede tardar unos minutos porque entrena un K-Means por cada k probado.

Si la ruta del CSV está mal, el notebook se detiene al inicio con un mensaje claro.

### Usar otro catálogo

El programa también acepta catálogos de USGS en formato CSV (reconoce columnas como `time`, `mag`, `latitude`, `longitude`, `depth` y `place`). Para usar los datos del SSN de otro periodo:

1. Entra al [catálogo del SSN](http://www2.ssn.unam.mx:8080/catalogo/).
2. Elige el periodo y descarga el CSV.
3. Guárdalo en `data/` y cambia `RUTA_CSV`.

### Menú interactivo (opcional)

Al final del notebook hay dos líneas comentadas. Quita el `#` para abrir un menú donde escribes el número de la opción (`0` para salir):

```python
menu_interactivo = Menu(RUTA_CSV, CARPETA_SALIDA, K)
menu_interactivo.correr()
```

| Tecla | Qué hace |
|---|---|
| 1 | Resumen de los datos, de la limpieza y correlación de Spearman |
| 2 | Categorías de magnitud (tabla e histograma) |
| 3 | Sismos por año (histograma) |
| 4 | Buscar el mejor número de zonas (k) |
| 5 | Entrenar K-Means y ver las zonas |
| 6 | Ejecutar todo y guardar resultados |
| 0 | Salir |

## Cómo funciona

### Flujo del análisis

1. **Carga y limpieza** (`Cargador`): lee el CSV saltando las líneas de metadatos, unifica los nombres de columnas y descarta registros inválidos, fuera de México y duplicados. La cuenta siempre cuadra: *leídos = inválidos + fuera de México + duplicados + finales*.
2. **Clasificación** (`Clasificador`): asigna a cada sismo una categoría según su magnitud.
3. **Exploración** (`Reporte`): estadísticos descriptivos, correlación de Spearman entre magnitud y profundidad, histogramas y gráficas.
4. **Elección de k** (`ModeloZonas`): prueba de 3 a 8 zonas y se queda con el k de mayor coeficiente de silhouette.
5. **Modelo final** (`ModeloZonas`): entrena K-Means con latitud, longitud y profundidad estandarizadas e interpreta cada zona.
6. **Despliegue** (`Menu`): une todo y guarda los resultados en una carpeta.

### Categorías de magnitud

| Rango de magnitud | Categoría |
|---|---|
| menor a 4 | `leve` |
| de 4 a menos de 6 | `moderado` |
| 6 o más | `fuerte` |

### Decisiones de diseño

- **Limpieza:** se descartan los registros sin magnitud calculable, los duplicados y los que caen fuera de una caja aproximada de México (latitud 13.5 a 33, longitud −119 a −86).
- **Variables estandarizadas:** latitud y longitud están en grados y la profundidad en kilómetros; sin estandarizar, la profundidad pesaría mucho más que la ubicación.
- **`n_init=10`:** K-Means se ejecuta con 10 arranques distintos y se conserva el mejor.
- **Silhouette con muestra:** se calcula con hasta 5,000 sismos para que sea rápido.
- **Semilla fija (42):** los resultados se repiten en cada ejecución.

### Clases

| Clase | Responsabilidad | Métodos principales |
|---|---|---|
| `Cargador` | Lee el CSV, lo limpia y lleva la cuenta de lo descartado | `leer()`, `limpiar()`, `calidad()` |
| `Clasificador` | Convierte magnitudes en categorías | `categorizar()`, `conteo()`, `porcentajes()` |
| `Reporte` | Calcula estadísticos y genera tablas y gráficas | `tabla_descriptiva()`, `correlacion()`, `histograma_ascii()`, `grafica_categorias()`, `grafica_anios()`, `grafica_mag_prof()`, `grafica_codo()`, `mapa_zonas()`, `guardar_resumen()` |
| `ModeloZonas` | Prueba distintos k, entrena K-Means y describe las zonas | `probar_k()`, `mejor_k()`, `entrenar()`, `evaluar()`, `centros()`, `resumen_zonas()` |
| `Menu` | Coordina las demás clases y ofrece las opciones al usuario | `correr()`, `ejecutar()`, `ejecutar_todo()` |

`Menu` crea y usa exactamente un objeto de cada una de las otras cuatro clases. El diagrama de clases completo está en la sección 2 del notebook.

### Archivos generados

Al ejecutar todo (opción 6 del menú o la sección 9.1 del notebook), la carpeta `resultados/` contiene:

| Archivo | Contenido |
|---|---|
| `resumen.md` | Todas las cifras y tablas del análisis, con las gráficas incluidas |
| `zonas.csv` | Una fila por zona: tamaño, ubicación, profundidad y magnitud |
| `prueba_k.csv` | Inercia y silhouette de cada k probado |
| `categorias.png` | Sismos por categoría de magnitud |
| `sismos_por_anio.png` | Actividad por año |
| `magnitud_vs_profundidad.png` | Magnitud contra profundidad |
| `codo_silhouette.png` | Método del codo y coeficiente de silhouette |
| `mapa_zonas.png` | Mapa con las zonas y sus centros |

## Resultados principales

- **Limpieza:** se descartaron 394 registros (0.14 %): 7 inválidos, 229 fuera de México y 158 duplicados.
- **Magnitud:** 256,222 sismos leves (90.41 %), 27,151 moderados (9.58 %) y 32 fuertes (0.01 %).
- **Actividad anual:** entre 15,527 sismos (2016) y 38,227 (2025); 2015 está incompleto.
- **Magnitud y profundidad:** correlación de Spearman de 0.224, una relación positiva pero débil.
- **Zonas:** el mejor modelo usa k = 3, con silhouette de 0.586.

| Zona | Sismos | % | Ubicación media (lat., lon.) | Profundidad media | Magnitud media | Estado más frecuente |
|---|---|---|---|---|---|---|
| 1 | 204,812 | 72.27 | 16.91, −98.54 (sur) | 19.25 km | 3.51 (máx. 8.2) | Oaxaca |
| 2 | 39,900 | 14.08 | 16.47, −94.53 (sureste) | 106.35 km | 3.71 (máx. 6.9) | Chiapas |
| 3 | 38,693 | 13.65 | 27.68, −112.49 (noroeste) | 11.41 km | 2.89 (máx. 6.4) | Baja California |

La zona 3 se separa con claridad; las zonas 1 y 2 se traslapan en el mapa y se distinguen sobre todo por la profundidad.

## Limitaciones

- K-Means supone grupos compactos y usa distancia euclidiana sobre grados, que es solo una aproximación.
- El catálogo depende de la sensibilidad de la red de estaciones, lo que puede sesgar los conteos por zona y por año.
- Las zonas son agrupamientos estadísticos, no fronteras geológicas.
- k = 3 es el extremo del rango probado (3 a 8).

## Posibles mejoras

- Probar otros algoritmos de agrupamiento, como DBSCAN, que no suponen grupos esféricos.
- Usar una distancia geográfica real en lugar de grados.
- Comparar los resultados con y sin la profundidad como variable.

## Fuente de los datos

Universidad Nacional Autónoma de México, Instituto de Geofísica, Servicio Sismológico Nacional (2022). *Catálogo de sismos*. doi:[10.21766/SSNMX/EC/MX](https://doi.org/10.21766/SSNMX/EC/MX)
