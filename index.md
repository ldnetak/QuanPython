# Basics of Quantum Information

Welcome to **Basics of Quantum Information**—a hands-on course designed to build intuition and mathematical fluency in quantum states, quantum gates, entanglement, and basic quantum protocols through interactive Jupyter notebooks.

## Course Overview

Quantum information treats information storage, transmission, and processing using quantum mechanical systems rather than classical bits alone. Throughout this course, you will pair concise theory and Dirac notation with executable code so you can inspect state vectors, Bloch spheres, circuit unitary matrices, and measurement statistics directly.

### Learning Outcomes
By the end of this course, you will be able to:
* Represent pure and mixed states using state vectors, density matrices, and Bloch sphere coordinates.
* Apply single-qubit and multi-qubit quantum gates and analyze circuit behavior with tensor products.
* Understand entanglement, Bell states, and non-local correlations.
* Trace foundational protocols such as quantum teleportation, superdense coding, and basic quantum algorithms.

## Prerequisites & Setup

* **Mathematics:** Comfort with complex numbers, basic linear algebra (vectors, inner products, matrices, eigenvalues), and elementary probability.
* **Programming:** Basic Python familiarity (variables, loops, NumPy arrays, plotting). No prior quantum computing background is required.
* **Environment:** Clone the repository, install dependencies from `requirements.txt`, and open the notebooks in Jupyter, VS Code, or your preferred cloud notebook environment.

## Course Syllabus

| Module | Topic | Notebook | Focus |
| :--- | :--- | :--- | :--- |
| **01** | Classical vs. Quantum Bits | `modules/01-qubits-and-superposition.ipynb` | Qubits, Dirac notation, superposition, measurement probabilities |
| **02** | Bloch Sphere & Single-Qubit Gates | `modules/02-single-qubit-gates.ipynb` | Pauli, Hadamard, phase gates, rotations, Bloch visualization |
| **03** | Multi-Qubit Systems & Tensor Products | `modules/03-multi-qubit-systems.ipynb` | Composite states, CNOT, controlled gates, circuit depth |
| **04** | Entanglement & Bell States | `modules/04-entanglement-bell-states.ipynb` | Bell basis, separable vs. entangled states, CHSH / correlations |
| **05** | Core Quantum Protocols | `modules/05-quantum-protocols.ipynb` | Quantum teleportation, superdense coding, no-cloning intuition |
| **06** | Intro to Quantum Algorithms & Noise | `modules/06-algorithms-and-noise.ipynb` | Interference, Deutsch-Jozsa / Grover basics, decoherence overview |

## How to Use Each Notebook

1. **Read & Run:** Work through cells in order so state definitions and helper functions stay in sync.
2. **Experiment:** Modify angles, initial states, or gate sequences before checking the summary cells.
3. **Practice:** Attempt the end-of-notebook exercises first, then review the solutions or hints provided.

## Course Resources & Support

* **Repository:** Browse all notebooks, datasets, and helper scripts in the GitHub repository.
* **Issues & Discussions:** Use GitHub Issues or Discussions to report notebook bugs, unclear explanations, or setup questions.