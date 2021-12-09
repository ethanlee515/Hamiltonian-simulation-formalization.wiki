# Hamiltonian Simulation Formulation

As our final project, we have started the formalization of the *Hamiltonian simulation algorithm* in Coq.

### Team

In alphabetical order by last name:
* Connor Clayton
* Yi (Ethan) Lee
* Manasi Shingane

## Abstract

To describe *analog* quantum computations, one may implement a domain-specific programming language.
We provide a formal treatment to the semantics of programs written in such a language.
Moreover, we make significant progress towards building a verified compiler from an analog computation to a *digital* one.
Our compiler targets OpenQasm which is compatible with quantum computer implementations at IBM Q.

# Introduction

TODO Quickly describe Hamiltonians, maybe refer to preliminary section or to textbook I guess
Just do it to the point of being able to say semantics is a matrix...

Mention properties of semantics...?
Certain instructions can be swapped...

Verified compilation is not a new concept.
The quintessential example is the CompCert compiler that verifiably compiles from C to assembly.
In our setting, compilation is done using *Trotterization*.
This is particularly challenging because we cannot hope our compilation to preserve semantics in the same way as typical verified compilers.
Rather, the user is required to pick an error parameter,
and the compiled OpenQasm's running time scales inversely with the error.

## Relevant works

Notable work on formally verified quantum computing using Coq has been done before, notably in [this library](https://rand.cs.uchicago.edu/vqc/) by Robert Rand, [SQIR/VOQC](https://github.com/inQWIRE/SQIR), and [QWIRE](https://github.com/inQWIRE/QWIRE). The first library implements the basics of quantum computation including qubits, measurements, and small quantum circuits and the latter three libraries implement many more advanced features.

TODO What about the work that verifiably implements Shor's factoring algorithm?

To the best of our knowledge, formal verification of Hamiltonian simulation semantics is new.
Our main contribution will be to prove theorems on the semantics of both commuting and non-commuting Hamiltonians, which will involve formulating a Coq representaion of the exponentiation of a matrix.

## Methodology

First, we will implement the formal syntax, following how `Imp` is parsed in the [Software Foundations textbook](https://softwarefoundations.cis.upenn.edu/plf-current/index.html).
We then either prove some facts on Hamiltonian evolution semantics, or implement compilation to quantum circuits. Both if time permits.

## Future directions

First we need to finish our end-to-end compilation.

Compilation is proven to be correct in a limit-based way.
Need precise error bounds.

Lastly, our generated OpenQasm is not very efficient.
The work [Paulihedral: A Generalized Block-Wise Compiler Optimization Framework For Quantum Simulation Kernels](https://arxiv.org/pdf/2109.03371.pdf) provides better strategies.
