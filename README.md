# Taller 1 — Sistema DataCo
## Fundamentos de Ciencia de Datos con Python
**Universidad Nacional de Colombia — Especialización en Estadística**
**Estudiante:** Felipe Sandoval Ramírez

---

## Descripción

Sistema de gestión de proyectos de análisis de datos implementado en Python puro
usando Programación Orientada a Objetos. El sistema modela el flujo de trabajo
de una empresa de análisis de datos llamada DataCo, permitiendo registrar
clientes, datasets, analistas y proyectos, y gestionar sus relaciones.

---

## Archivos del repositorio

| Archivo | Descripción |
|---|---|
| `taller1_dataco_completo.ipynb` | Notebook principal con implementación y pruebas |
| `bitacora_decisiones_dataco.md` | Evidencia de uso de IA — 41 decisiones documentadas |

---

## Clases implementadas

| Clase | Responsabilidad |
|---|---|
| `Cliente` | Representa a una organización que contrata servicios a DataCo |
| `Dataset` | Conjunto de datos con ciclo de vida y métrica de calidad estimada |
| `Analista` | Personal interno con gestión de carga de trabajo |
| `Proyecto` | Unidad de trabajo que integra cliente, datasets y analistas |
| `SistemaDataCo` | Gestor central — actúa como base de datos en memoria |

---

## Cómo ejecutar

1. Abrir `taller1_dataco_completo.ipynb` en Jupyter Notebook o Google Colab
2. Ejecutar las celdas en orden secuencial de arriba a abajo
3. Cada sección incluye celdas Markdown con justificación de las decisiones tomadas

---

## Cobertura de pruebas

| Clase | Grupos de prueba |
|---|---|
| Cliente | 8 |
| Dataset | 8 |
| Analista | 10 |
| Proyecto | 14 |
| SistemaDataCo | 16 |
| **Total** | **56 grupos — ~150 casos** |

---

## Uso de IA

El archivo `bitacora_decisiones_dataco.md` documenta cronológicamente las
41 decisiones de diseño tomadas durante el desarrollo del taller, siguiendo
el formato:

- **Problema identificado**
- **Alternativas consideradas**
- **Decisión final**
- **Justificación técnica**

El proceso siguió una metodología iterativa: primero diseño arquitectural,
luego revisión crítica del diseño, luego implementación clase por clase con
pruebas unitarias, y finalmente integración en un único notebook ejecutable.

---

## Principios de POO aplicados

- **Encapsulamiento** — atributos protegidos, getters con copia, setters con validación
- **Responsabilidad Única** — cada clase tiene exactamente un propósito
- **Tell, Don't Ask** — protocolo `asignar_proyecto()` / `liberar_proyecto()`
- **Patrón Facade** — `SistemaDataCo` como único punto de entrada al sistema
- **Máquina de estados** — transiciones de `Proyecto` controladas por diccionario
