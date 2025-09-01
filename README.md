# Problema del Viajante (TSP) - Equipo 5

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-En%20Desarrollo-orange.svg)](#)

## 📖 Descripción

Este proyecto aborda el **Problema del Viajante (Traveling Salesman Problem - TSP)**, uno de los problemas más conocidos en optimización combinatoria.

### ¿Qué es el TSP?

El TSP busca encontrar la **ruta más corta** que:

- Visite todas las ciudades exactamente una vez
- Regrese al punto de origen
- Minimice la distancia total recorrida

### Formulación del Problema

- **Entrada**: Un conjunto de n ciudades y las distancias entre cada par
- **Salida**: La ruta de menor costo que conecte todas las ciudades
- **Complejidad**: NP-Hard (no existe solución eficiente conocida para casos grandes)

## 🎯 Objetivos del Proyecto

- Implementar diferentes algoritmos para resolver el TSP
- Comparar la eficiencia y calidad de las soluciones
- Analizar el comportamiento con diferentes tamaños de problema
- Visualizar las rutas encontradas

## 🛠️ Algoritmos a Implementar

### 1. Fuerza Bruta

- **Complejidad**: O(n!)
- **Uso**: Instancias pequeñas (≤ 10 ciudades)
- **Garantía**: Solución óptima

### 2. Programación Dinámica (Held-Karp)

- **Complejidad**: O(n²2ⁿ)
- **Uso**: Instancias medianas (≤ 20 ciudades)
- **Garantía**: Solución óptima

### 3. Algoritmos Heurísticos

- **Vecino más Cercano**: Rápido, aproximado
- **2-opt**: Mejora soluciones existentes
- **Algoritmos Genéticos**: Para instancias grandes

## 📋 Tecnologías Planificadas

- **Python 3.8+**: Lenguaje principal
- **NumPy**: Cálculos matemáticos y matrices
- **Matplotlib**: Visualización de grafos y rutas
- **NetworkX**: Manejo de estructuras de grafos (opcional)

## �️ Estructura Planificada del Proyecto

```
E5-TSP/
├── src/
│   ├── algorithms/          # Implementaciones de algoritmos
│   ├── utils/              # Utilidades (visualización, datos)
│   └── main.py             # Punto de entrada principal
├── data/
│   ├── examples/           # Casos de prueba pequeños
│   └── benchmark/          # Instancias estándar del TSP
├── docs/                   # Documentación del proyecto
├── tests/                  # Pruebas unitarias
└── README.md
```

## 🚀 Estado del Proyecto

- [x] Definición del problema y objetivos
- [x] Investigación de algoritmos
- [ ] Implementación de algoritmos básicos
- [ ] Sistema de visualización
- [ ] Casos de prueba
- [ ] Análisis de rendimiento
- [ ] Documentación completa

## 👥 Equipo 5

| Integrante | Responsabilidad Principal             |
| ---------- | ------------------------------------- |
| Miembro 1  | Algoritmos exactos (Fuerza Bruta, DP) |
| Miembro 2  | Algoritmos heurísticos                |
| Miembro 3  | Algoritmos evolutivos                 |
| Miembro 4  | Visualización y análisis              |
| Miembro 5  | Testing y documentación               |

## 🔗 Referencias

1. **Applegate, D. et al.** - _The Traveling Salesman Problem: A Computational Study_
2. **Held, M. & Karp, R.M.** - A dynamic programming approach to sequencing problems
3. **Christofides, N.** - Worst-case analysis of a new heuristic for the TSP

---

_Proyecto en desarrollo - Curso de Inteligencia Artificial, Universidad 2025-II_
