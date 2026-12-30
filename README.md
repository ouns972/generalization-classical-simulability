# Generalization of Learning Algorithms and Classical Simulability of Quantum Circuits

Ouns El Harzli, Jean-François Bobier, Matt Langione, and Yudong Cao

[Paper (PDF)](generalization_and_classical_simulability.pdf)

Can we generate a dataset classically for which generalizing to new examples requires simulating a quantum computation?

We connect supervised prediction to verified quantum search. Each example pairs a quantum instance with a program that reveals a random label when given a valid witness. Under classical indistinguishability obfuscation, we show that for instances with polynomially many valid witnesses, an efficient classical predictor with an inverse-polynomial advantage over random guessing yields a classical algorithm that finds witnesses with inverse-polynomial probability. When the witness is unique, recovering it amounts to simulating the quantum circuit’s designated output.
