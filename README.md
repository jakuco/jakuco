# Hi, I'm Jorge 👋

**Desarrollador de Software · Python, Neo4j, Airflow y LLMs**

Graduado en Ingeniería en Ciencias de la Computación (Universidad de Cuenca,
Ecuador). Construyo sistemas que combinan datos estructurados con modelos de
lenguaje de forma **verificable**.

En mi tesis de titulación diseñé un sistema de recomendación nutricional que
**separa la decisión nutricional de la generación textual**: un grafo de
conocimiento aplica filtros deterministas, un optimizador entero-mixta
selecciona recetas y porciones bajo restricciones explícitas, y el modelo de
lenguaje solo redacta la explicación de un plan ya decidido.

El resultado: el score RAGAS subió de **0.648 a 0.902** al añadir la
optimización (Wilcoxon, p = 0.0156), con cobertura energética del
**99.6 %–103.7 %** del objetivo.

---

## Proyectos

### 🧠 Nutritional Recommendation System — GraphRAG + MILP

[![Apache Airflow](https://img.shields.io/badge/Airflow-3.1.7-017cee.svg)](https://airflow.apache.org)
[![Neo4j](https://img.shields.io/badge/Neo4j-5.18-018b4f.svg)](https://neo4j.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/jakuco/nutrition-graphrag-milp-system/blob/main/LICENSE)

Grafo de conocimiento en Neo4j con 1.004 alimentos, ponderación de la
confiabilidad de 11 fuentes con AHP, búsqueda híbrida (score de fuente +
similitud coseno), optimización MILP con PuLP/CBC y evaluación RAGAS con 6
condiciones experimentales.

→ **[jakuco/nutrition-graphrag-milp-system](https://github.com/jakuco/nutrition-graphrag-milp-system)**

### 🥗 Food Data Extraction and Homologation Pipeline

[![Python](https://img.shields.io/badge/python-3.12-blue.svg)](https://github.com/jakuco/food-data-extraction-pipeline)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/jakuco/food-data-extraction-pipeline/blob/main/LICENSE)

Extracción de tablas de composición nutricional y densidades desde PDF con
`pdfplumber`, homologación de ingredientes con RapidFuzz en 4 estrategias,
cascada de densidades USFQ → GABAS → FAO → imputación bootstrap, y validación
del cálculo nutricional con MAPE / MAE / RMSE.

→ **[jakuco/food-data-extraction-pipeline](https://github.com/jakuco/food-data-extraction-pipeline)**

---

## Publicación

> **GraphRAG–MILP Architecture for Personalized and Traceable Nutritional Recommendation**
> Jorge Buelvas, Victoria Abril-Ulloa, Mauricio Espinoza-Mejía
> *Springer CCIS* (ICAT 2026) — Aceptado

---

## Stack

`Python` · `TypeScript` · `Neo4j` · `Cypher` · `Apache Airflow` · `FastAPI` ·
`PuLP` / `CBC` · `PostgreSQL` · `Docker` · `MQTT` · `NestJS` · `Drizzle ORM` ·
`pdfplumber` · `RapidFuzz` · `RAGAS` · `Pandas` · `PyQt6` · `Matplotlib`

---

## Contacto

- Correo institucional: `jorge.buelvas@ucuenca.edu.ec`
- LinkedIn: [linkedin.com/in/jakuco](https://www.linkedin.com/in/jakuco)
