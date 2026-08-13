<p align="center">
  <img src="assets/minitorch_logo.png" alt="MiniTorch logo" width="700">
</p>

<p align="center">
  <a href="https://minitorch.github.io/">Official MiniTorch Website</a> ·
  <a href="https://github.com/minitorch/minitorch">Official Repository</a>
</p>

# MiniTorch — Deep Learning Framework from Scratch

A PyTorch-inspired deep learning framework implemented from the ground up to understand the systems behind modern machine learning libraries.

## Overview

MiniTorch was completed as part of **CS 5781: Machine Learning Engineering** at Cornell Tech.

The project was built progressively across five modules, starting from basic tensor and module abstractions and ending with an end-to-end neural network framework capable of training modern models.

Rather than relying on existing deep learning libraries as black boxes, the implementation focused on the core engineering components behind automatic differentiation, tensor computation, efficient CPU execution, CUDA acceleration, and neural network training.

## Key Components

### Automatic Differentiation

Implemented a reverse-mode automatic differentiation engine supporting:

- computation graph construction
- gradient tracking
- backpropagation
- chain-rule-based derivative propagation
- reusable scalar and tensor operations

### Tensor Operations

Built the tensor system used throughout the framework, including:

- tensor indexing and storage
- broadcasting
- elementwise operations
- reductions
- matrix multiplication
- shape transformations

### CPU and CUDA Backends

Implemented lower-level tensor operations for both CPU and GPU execution.

Core primitives included:

- `map`
- `zip`
- `reduce`
- broadcasting
- matrix multiplication

The CPU backend used parallel execution techniques, while the CUDA backend implemented GPU kernels for accelerating tensor computations.

### Neural Network Components

Built reusable neural network abstractions and training components on top of the tensor and autodiff systems.

The resulting framework supports defining, training, and evaluating neural networks using a PyTorch-like programming model.

## Technical Highlights

- Implemented a complete autodifferentiation and backpropagation system from scratch.
- Built tensor broadcasting and low-level tensor operation primitives.
- Developed parallel CPU and CUDA execution backends.
- Implemented 1D and 2D convolution operations.
- Designed modular neural network components on top of the tensor engine.
- Trained an NLP classifier with the completed framework, achieving approximately **0.74 accuracy on SST-2**.

## Project Progression

```text
Module 0 — Fundamentals
    ↓
Testing, modules, and visualization

Module 1 — Autodifferentiation
    ↓
Computation graphs and backpropagation

Module 2 — Tensors
    ↓
Tensor storage, indexing, broadcasting, and operations

Module 3 — Efficiency
    ↓
Parallel CPU execution and CUDA kernels

Module 4 — Networks
    ↓
Neural network components and end-to-end model training
```

## Source Code

The source code is intentionally not included in this public repository.

This project was completed as a programming-intensive course assignment, and the implementation is kept private to avoid publicly distributing assignment solutions and to respect academic-integrity and assignment-sharing considerations.

This repository serves as a technical overview of the work completed and the systems implemented.

## Notes

- Place the logo image at `assets/minitorch_logo.png` so the header image renders correctly.
- The header logo/image is based on the official MiniTorch project branding.

## Course

**CS 5781 — Machine Learning Engineering**  
Cornell Tech, Fall 2025

Instructor: Ramtin Keramati, PhD

Course materials adapted from MiniTorch materials by Prof. Alexander (Sasha) Rush.
