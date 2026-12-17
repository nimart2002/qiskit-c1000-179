# Lección 1 · Ejercicios

Estado: ✅ hecho · ⚠️ con huecos · ⏳ pendiente

## Bloque A · Información clásica

| # | Enunciado | Estado | Notas de la corrección |
|---|---|---|---|
| A1 | Las 4 operaciones deterministas sobre un bit como matrices. ¿Cuáles son invertibles? | ✅ | Argumento natural: invertible ⇔ f biyectiva ⇔ permutación. |
| A2 | Una matriz estocástica lleva vectores de probabilidad a vectores de probabilidad. | ⚠️ | Falta probar la **no negatividad** de Mv. Usa el convenio de índices (fila, columna). |
| A3 | ¿En qué orden se multiplican las matrices al componer operaciones? | ✅ | Primero M₁ y luego M₂ ⇒ M₂M₁. |
| Reto | ¿Es siempre estocástica la inversa de una matriz estocástica invertible? Demuéstralo o da un contraejemplo. | ⏳ | |

## Bloque B · Estados y medida
Saltado por trivial. Idea clave a retener: |+i⟩ y |−i⟩ **no** son el mismo estado (fase relativa, no global).

## Ejercicios no triviales

### E1 · Distinguibilidad
a) Encuentra U tal que "U + medida estándar" distinga con certeza |+i⟩ de |−i⟩.
   **Escribe U como producto de puertas** (X, Y, Z, H, S, S†, T).
b) Dos estados son distinguibles con certeza mediante "unitaria + medida estándar" ⇔ son ortogonales.

| Parte | Estado | Notas |
|---|---|---|
| (⇐) ortogonales ⇒ distinguibles | ✅ | U = \|0⟩⟨i\| + \|1⟩⟨j\|. |
| (⇒) distinguibles ⇒ ortogonales | ⏳ | No dar por hecho que U es la matriz de cambio de base. Pista: ¿qué forma tiene U\|i⟩ si medirlo da 0 con certeza? ¿Qué conservan las unitarias? |
| U concreta para \|±i⟩ como producto de puertas | ⏳ | Comprobar en `qiskit.ipynb`. |

### E2 · Estructura de U(2)
Demuestra que toda U ∈ U(2) se escribe como e^{iα}V con V ∈ SU(2), y que toda V ∈ SU(2) tiene la forma
(a, −b̄; b, ā) con |a|² + |b|² = 1. Interpreta la puerta `U(θ, φ, λ)` de Qiskit: ¿cuántos parámetros reales tiene y por qué?

Estado: ⏳