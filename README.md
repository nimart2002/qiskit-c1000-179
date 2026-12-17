# Qiskit C1000-179 · Camino al expertise

Repositorio personal de teoría y ejercicios para preparar el examen
**IBM Certified Quantum Computation using Qiskit v2.X Developer – Associate (C1000-179)**
y, después, ir más allá.

## El examen

| | |
|---|---|
| Preguntas | 68 (tipo test) |
| Tiempo | 90 min (≈ 80 s por pregunta) |
| Aprobado | 47 / 68 |
| Versión | Qiskit **2.x** |

Áreas (ver `examen/temario.md` para el checklist):
1. Performing quantum operations
2. Visualizing quantum circuits, measurements, and states
3. Creating quantum circuits
4. Running quantum circuits
5. Using the Sampler primitive
6. Using the Estimator primitive
7. Retrieving and analyzing circuit results
8. Operating with OpenQASM 3

## Plan (~20 semanas, 1–2 h/día)

| Fase | Semanas | Carpeta | Curso de IBM Quantum Learning |
|---|---|---|---|
| 0. Entorno | 1 | `00-entorno/` | — |
| 1. Fundamentos | 2–5 | `01-basics-of-qi/` | I. Basics of quantum information |
| 2. Algoritmos | 6–9 | `02-fundamentals-of-algorithms/` | II. Fundamentals of quantum algorithms |
| 3. Formulación general | 10–12 | `03-general-formulation/` | III. General formulation of quantum information |
| 4. Núcleo del examen | 13–16 | `04-qc-in-practice/` | IV. Quantum computing in practice + docs de Qiskit |
| 5. Simulacros | 17–20 | `examen/` | Sample test oficial + assessment de Pearson |
| Expertise | después | `05-qec/` | V. Foundations of quantum error correction |

## Cómo trabajo (reglas de juego)

Basado en *Staying Sharp* (Stanford CS193T, clase 8):

- **Lucha productiva:** intento primero, consulto después.
- **Líneas rojas:** ver `registro.md`.
- **Solo ejercicios no triviales:** demostrar, construir, detectar trampas.
- **Escribo mis propias preguntas de examen** (`examen/preguntas-propias.md`).
- **Registro de dependencia de IA** una línea por sesión (`registro.md`).

## Estructura de cada lección

```
NN-nombre-leccion/
├── teoria.md        # apuntes (resumen + lo que yo añada)
├── ejercicios.md    # enunciados y estado
├── soluciones/      # MIS soluciones (fotos, .md, LaTeX)
└── qiskit.ipynb     # comprobaciones en código (lo escribo yo)
```

## Entorno

```bash
python -m venv qiskit-env
source qiskit-env/bin/activate        # Windows: qiskit-env\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Comprobación: abrir `00-entorno/comprobar_entorno.ipynb`; la versión de Qiskit debe empezar por `2.`.