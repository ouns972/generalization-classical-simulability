# Generalization of Learning Algorithms and Classical Simulability of Quantum Circuits

Ouns El Harzli, Jean-François Bobier, Matt Langione, and Yudong Cao

[Read the preprint (PDF)](generalization_and_classical_simulability.pdf) · [Initial public release (v1.0.0)](https://github.com/ouns972/generalization-classical-simulability/releases/tag/v1.0.0)

## Overview

Can a classically generated dataset require a learner to simulate a quantum computation in order to generalize? This paper connects supervised prediction to verified quantum search. Each example conceals an independent random label that a valid witness reveals. Under the assumptions in the paper, a classical predictor that performs better than chance on fresh examples yields a classical algorithm for finding witnesses. When the witness is unique, recovering it amounts to simulating the designated output.

## File verification

The [SHA-256 checksum](SHA256SUMS) identifies the PDF in the initial release. Download both files into the same directory and run `shasum -a 256 -c SHA256SUMS` on macOS or `sha256sum -c SHA256SUMS` on Linux.
