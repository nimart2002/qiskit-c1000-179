# Temario C1000-179 · Checklist

Marca cada punto cuando puedas **producirlo sin consultar** (no solo reconocerlo).

## 1. Performing quantum operations
- [ ] Puertas de 1 y 2 qubits, matrices y relaciones entre ellas
- [ ] `Operator`, `Statevector`, `SparsePauliOp`
- [ ] Orden de los qubits en Qiskit (little-endian)

## 2. Visualizing quantum circuits, measurements, and states
- [ ] `QuantumCircuit.draw` (estilos text / mpl / latex)
- [ ] `plot_histogram`, `plot_bloch_multivector`, `plot_state_city`, etc.

## 3. Creating quantum circuits
- [ ] Registros, medidas, barreras, composición, puertas controladas
- [ ] Parámetros (`Parameter`, `assign_parameters`)
- [ ] Control de flujo dinámico

## 4. Running quantum circuits
- [ ] Transpilación (`generate_preset_pass_manager`, niveles de optimización, ISA)
- [ ] Modos de ejecución: job, session, batch
- [ ] Backends simulados y reales

## 5. Using the Sampler primitive
- [ ] `SamplerV2`, PUBs, shots
- [ ] Acceso a `result[i].data.<registro>`

## 6. Using the Estimator primitive
- [ ] `EstimatorV2`, observables, PUBs, broadcasting
- [ ] Opciones de precisión y mitigación de errores

## 7. Retrieving and analyzing circuit results
- [ ] `get_counts`, bitstrings, valores esperados, desviaciones

## 8. Operating with OpenQASM 3
- [ ] `qasm3.dumps` / `qasm3.loads`