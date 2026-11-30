# QuanPython: Qiskit 101

A beginner-friendly collection of **9 Jupyter notebooks** that walk through quantum computing with [Qiskit](https://www.ibm.com/quantum/qiskit): from your first circuit to entanglement, superdense coding and quantum teleportation.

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

## Notes

- Qiskit uses **little-endian** bit ordering: qubit 0 is the rightmost bit of a printed bitstring.
- Written for the Qiskit 1.x API (`qiskit>=1.2`, `qiskit-aer>=0.15`). Notebooks avoid APIs that were removed in Qiskit 2.0.
- To run on real hardware, create an IBM Quantum account and use `qiskit-ibm-runtime`.

## Contributing

Issues and pull requests are welcome. Please clear notebook outputs before committing (`jupyter nbconvert --clear-output --inplace <file>`).

## License

MIT
