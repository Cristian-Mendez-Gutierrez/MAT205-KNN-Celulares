# Recomendador de Gama de Celular — KNN

Sistema de clasificación que predice a qué gama de mercado pertenece un celular
(Alta, Media o Baja) a partir de sus especificaciones técnicas, usando el algoritmo
K-Nearest Neighbors (KNN).

> Proyecto académico — MAT205 | Universidad San Francisco Xavier de Chuquisaca  
> Estudiante: Marco Antonio Sanchez Galarza

---

## ¿Qué hace el proyecto?

Dado un celular con sus especificaciones técnicas, el modelo predice si pertenece a:

- **Gama Alta** — RAM 8–16 GB, precio $700–$1.400
- **Gama Media** — RAM 4–8 GB, precio $250–$700
- **Gama Baja** — RAM 2–4 GB, precio $80–$250

El sistema usa 7 atributos para clasificar:

| Atributo | Ejemplo |
|---|---|
| RAM (GB) | 6 |
| Precio (USD) | 320 |
| Batería (mAh) | 4500 |
| Almacenamiento (GB) | 128 |
| Cámara (MP) | 48 |
| Pantalla (pulgadas) | 6.4 |
| Núcleos del procesador | 6 |

---

## Estructura del repositorio

```
MAT205-KNN-Celulares/
├── knn_celulares.py    # Código principal del modelo
├── CLAUDE.md           # Contexto del proyecto para Claude Code
└── README.md           # Este archivo
```

---

## Cómo ejecutarlo en Google Colab

### Paso 1 — Abrir Colab
Ve a [colab.research.google.com](https://colab.research.google.com) y crea un nuevo cuaderno.

### Paso 2 — Subir el archivo
En el menú lateral de Colab, haz clic en el ícono de carpeta y sube `knn_celulares.py`.

### Paso 3 — Ejecutar
Copia el contenido del archivo en celdas separadas (cada bloque `# CELDA N` es una celda)
y ejecútalas en orden con `Shift + Enter`.

Las librerías necesarias ya vienen preinstaladas en Colab. Si usas otro entorno,
instálalas con:

```
pip install numpy pandas scikit-learn matplotlib seaborn
```

---

## Cómo funciona celda por celda

| Celda | Qué hace |
|---|---|
| 1 | Instala librerías (opcional en Colab) |
| 2 | Importa todas las librerías necesarias |
| 3 | Genera el dataset de 240 celulares simulados |
| 4 | Normaliza los datos y divide en entrenamiento/prueba |
| 5 | Busca el mejor valor de K con validación cruzada |
| 6 | Entrena el modelo y muestra el reporte de clasificación |
| 7 | Genera 6 gráficas de análisis |
| 8 | Predice la gama de nuevos celulares |

---

## Ejemplo de salida

Al ejecutar la celda 8, la terminal muestra:

```
=======================================================
  PREDICCIÓN PARA NUEVOS CELULARES
=======================================================

  📱 Samsung Galaxy S24
     RAM: 12 GB  |  Precio: $950  |  Cámara: 108 MP
     🟢 Predicción → Gama Alta  (confianza: 100.0%)

  📱 Motorola Moto G84
     RAM: 4 GB  |  Precio: $380  |  Cámara: 48 MP
     🔵 Predicción → Gama Media  (confianza: 100.0%)

  📱 Alcatel 1S
     RAM: 2 GB  |  Precio: $130  |  Cámara: 12 MP
     🔴 Predicción → Gama Baja  (confianza: 100.0%)
```

Para consultar otros celulares, cambia los valores en la celda 8:

```python
nuevos = pd.DataFrame({
    "ram_gb":             [6  ],
    "precio_usd":         [320],
    "bateria_mah":        [4500],
    "almacenamiento_gb":  [128],
    "camara_mp":          [48 ],
    "pantalla_pulgadas":  [6.4],
    "procesador_nucleos": [6  ],
})
nombres = ["Nombre del celular"]
```

---

## Dataset

El dataset fue generado de forma simulada con `numpy` usando rangos basados
en el mercado latinoamericano real:

- 240 celulares en total — 80 por cada gama
- Semilla fija `random_state=42` para reproducibilidad
- División: 75% entrenamiento / 25% prueba (estratificada)

---

## Resultados del modelo

| Métrica | Valor |
|---|---|
| Mejor K encontrado | 1 |
| Accuracy (conjunto de prueba) | 100% |
| Método de búsqueda de K | Cross-validation 5 pliegues |
| Métrica de distancia | Euclidiana |

> El 100% de accuracy se debe a que el dataset simulado tiene rangos bien
> diferenciados entre gamas. Con datos reales se esperaría entre 85% y 95%.

---

## Dependencias

```
numpy>=1.24.0
pandas>=2.0.0
scikit-learn>=1.3.0
matplotlib>=3.7.0
seaborn>=0.12.0
```

---

## Contexto académico

Este proyecto forma parte de la **Fase 2** del trabajo final de MAT205.
El método KNN fue elegido para el **Escenario B**: predicción de variable
categórica a partir de variables continuas.

Los 6 métodos investigados en la Fase 1 fueron:

| Escenario | Método 1 | Método 2 |
|---|---|---|
| A — Continua ← continuas | Regresión Lineal Múltiple | SVR |
| B — Categórica ← continuas | **KNN** ← elegido | Random Forest |
| C — Categórica ← continuas | Árbol de Decisión | SVM |

---

## Licencia

Proyecto académico de uso educativo.
