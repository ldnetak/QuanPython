# QuanPython: Qiskit 101

A beginner-friendly collection of **24 Jupyter notebooks** that walk through quantum computing with [Qiskit](https://www.ibm.com/quantum/qiskit): from your first circuit to entanglement, classic algorithms, noise, variational methods and quantum information.

Every notebook is self-contained and runs locally on a simulator, with no IBM account required.

## Quick start

```bash
git clone https://github.com/ldnetak/QuanPython.git
cd QuanPython
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## Contents

### 1. Basics

| Notebook | What you learn |
|---|---|
| [01_first_circuit](01_first_circuit.ipynb) | Build a one-qubit circuit, draw it, and run it on a simulator. |
| [02_single_qubit_gates](02_single_qubit_gates.ipynb) | Inspect the matrices and effects of the most common single-qubit gates. |
| [03_measurement_bases](03_measurement_bases.ipynb) | Measure in the Z basis and the X basis, and see how the outcome statistics differ. |
| [04_bloch_sphere_and_rotations](04_bloch_sphere_and_rotations.ipynb) | Visualise single-qubit states on the Bloch sphere using rotation gates. |

### 2. Entanglement & Protocols

| Notebook | What you learn |
|---|---|
| [05_bell_state](05_bell_state.ipynb) | Create the maximally entangled state (\|00> + \|11>)/sqrt(2). |
| [06_ghz_state](06_ghz_state.ipynb) | Entangle n qubits into (\|00...0> + \|11...1>)/sqrt(2). |
| [07_multi_qubit_gates](07_multi_qubit_gates.ipynb) | Truth tables for CNOT, CZ, SWAP and Toffoli. |
| [08_superdense_coding](08_superdense_coding.ipynb) | Send two classical bits by transmitting a single qubit, using a shared Bell pair. |
| [09_quantum_teleportation](09_quantum_teleportation.ipynb) | Teleport an arbitrary qubit state using entanglement (deferred-measurement version). |

### 3. Quantum Algorithms

| Notebook | What you learn |
|---|---|
| [10_deutsch_jozsa](10_deutsch_jozsa.ipynb) | Decide whether a function is constant or balanced with a single query. |
| [11_bernstein_vazirani](11_bernstein_vazirani.ipynb) | Recover a hidden bitstring with one oracle query. |
| [12_grover_search](12_grover_search.ipynb) | Find a marked item among 2^n with about sqrt(2^n) queries. |
| [13_quantum_fourier_transform](13_quantum_fourier_transform.ipynb) | Implement the QFT by hand and verify it against the classical DFT matrix. |
| [14_quantum_phase_estimation](14_quantum_phase_estimation.ipynb) | Estimate the eigenphase of a unitary using the inverse QFT. |
| [15_quantum_random_numbers](15_quantum_random_numbers.ipynb) | Generate random integers from measurements of qubits in superposition. |

### 4. Noise & Transpilation

| Notebook | What you learn |
|---|---|
| [16_noise_models](16_noise_models.ipynb) | Simulate imperfect hardware with depolarizing and readout errors. |
| [17_transpilation](17_transpilation.ipynb) | See how circuits are mapped to a hardware topology and basis gate set. |

### 5. Variational Algorithms

| Notebook | What you learn |
|---|---|
| [18_vqe_from_scratch](18_vqe_from_scratch.ipynb) | Find the ground-state energy of a 2-qubit Hamiltonian with a variational circuit and SciPy. |
| [19_qaoa_maxcut](19_qaoa_maxcut.ipynb) | Solve MaxCut on a 4-node ring with a depth-1 QAOA and a parameter grid search. |

### 6. Quantum Information

| Notebook | What you learn |
|---|---|
| [20_density_matrix_and_entropy](20_density_matrix_and_entropy.ipynb) | Compute reduced states, purity and entropy for a Bell pair. |
| [21_parameterized_circuits](21_parameterized_circuits.ipynb) | Use `Parameter` objects and sweep them to trace out expectation curves. |
| [22_chsh_inequality](22_chsh_inequality.ipynb) | Violate the classical bound S <= 2 using an entangled pair. |
| [23_bb84_key_distribution](23_bb84_key_distribution.ipynb) | Simulate BB84, including an eavesdropper who raises the error rate to ~25%. |
| [24_primitives_sampler_estimator](24_primitives_sampler_estimator.ipynb) | Use the reference `StatevectorSampler` and `StatevectorEstimator` (same API as Qiskit Runtime primitives). |

## Notes

- Qiskit uses **little-endian** bit ordering: qubit 0 is the rightmost bit of a printed bitstring.
- Tested against the Qiskit 1.x API (`qiskit>=1.2`, `qiskit-aer>=0.15`). Notebooks avoid APIs that were removed in Qiskit 2.0.
- To run on real hardware, create an IBM Quantum account and use `qiskit-ibm-runtime`.

## Contributing

Issues and pull requests are welcome. Please clear notebook outputs before committing (`jupyter nbconvert --clear-output --inplace <file>`).

## License

MIT
