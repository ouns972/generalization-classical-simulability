# Generalization of Learning Algorithms and Classical Simulability of Quantum Circuits

Ouns El Harzli, Jean-François Bobier, Matt Langione, and Yudong Cao

[Paper (PDF)](generalization_and_classical_simulability.pdf) · [Zenodo](https://doi.org/10.5281/zenodo.25781405)

Can we generate a dataset classically for which generalizing to new examples requires simulating a quantum computation?

We connect supervised prediction to verified quantum search. Each example pairs a quantum instance with a program that reveals a random label when given a valid witness. Under classical indistinguishability obfuscation, we show that for instances with polynomially many valid witnesses, an efficient classical predictor with an inverse-polynomial advantage over random guessing yields a classical algorithm that finds witnesses with inverse-polynomial probability. When the witness is unique, recovering it amounts to simulating the quantum circuit’s designated output.

## Citation

```bibtex
@misc{elharzli2026generalization,
  author    = {El Harzli, Ouns and Bobier, Jean-François and Langione, Matt and Cao, Yudong},
  title     = {Generalization of Learning Algorithms and Classical Simulability of Quantum Circuits},
  year      = {2026},
  publisher = {Zenodo},
  note      = {Preprint, version 1.0},
  doi       = {10.5281/zenodo.25781405},
  url       = {https://doi.org/10.5281/zenodo.25781405}
}
```
