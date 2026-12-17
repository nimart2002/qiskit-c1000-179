# Lección 1 · Single systems

> Resumen de partida. Amplíalo con tus propias palabras: escribir los apuntes tú es parte del aprendizaje.

## Información clásica
- Estado probabilístico de un sistema con estados clásicos Σ: vector de probabilidad
  (entradas ≥ 0 que suman 1; **las dos condiciones**).
- Operación determinista: función f: Σ → Σ; matriz con un 1 en la fila f(a) de la columna a.
  Invertible ⇔ f biyectiva ⇔ matriz de permutación.
- Operación probabilística: matriz estocástica (entradas ≥ 0, columnas que suman 1).
- Composición: primero M₁, después M₂ ⇒ M₂M₁.
  ⚠️ En los circuitos el tiempo va de izquierda a derecha; en el producto de matrices, de derecha a izquierda.

## Estados cuánticos
- Vector complejo de norma 2 igual a 1, en la base estándar {|0⟩, |1⟩}: |0⟩ = (1,0)ᵀ y |1⟩ = (0,1)ᵀ.
- Las coordenadas dependen de la base: |+⟩ = (1,0)ᵀ en la base {|+⟩, |−⟩}.
- Estados notables (|0⟩ + c|1⟩)/√2, donde la etiqueta es c:
  |+⟩ (c = 1), |−⟩ (c = −1), |+i⟩ (c = i), |−i⟩ (c = −i). Son los autovectores de X e Y.
- Medida en la base estándar: P(a) = |⟨a|ψ⟩|².

## Fases
- **Fase global**, e^{iθ}|ψ⟩: multiplica todas las componentes y no es física.
- **Fase relativa** entre componentes: sí es física, aunque la medida estándar no la vea.
  Ejemplos: |+⟩ frente a |−⟩, y |+i⟩ frente a |−i⟩ (son ortogonales, no el mismo estado).

## Operaciones unitarias
- U†U = I ⇔ U conserva la norma 2. Toda operación cuántica es reversible.
- Puertas: X, Y, Z, H, S = diag(1, i), T = diag(1, e^{iπ/4}); S² = Z, T² = S.
- Medir "en otra base" = aplicar una unitaria y después medir en la base estándar.

## Qiskit
- `qiskit.quantum_info.Statevector`, `qiskit.quantum_info.Operator`.
- `Statevector.evolve(op)`, `Statevector.probabilities_dict()`, `.draw("latex")`.

## Mis notas
_(aquí)_