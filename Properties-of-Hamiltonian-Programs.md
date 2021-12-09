# Properties of Hamiltonian Programms

Semantics stuff...

Commuting stuff...?

We aim to prove when different Hamiltonians have the same semantics, that is, when they have the same effect on any given state.
In particular, if `H_1` and `H_2` commute, then `(H_1: t_1) (H_2: t_2)` and `(H_2: t_2) (H_1: t_1)` have the same semantics. 

One challenge will be representing matrix exponentials. We plan to define this symbolically (since the formal definition requires an infinite sum) and state valid rewrite rules that respect Schrödinger's equation.

## Methodology

* Define Hermitian property of a matrix (i.e. matrix is self-adjoint)
* Define matrix diagonalization
* Prove that Hermitian matrices are diagonalizable
* Prove that Hermitian matrices have real eigenvalues
* Define Tensor products and Kronecker products.
* Prove that Hermitian matrices are closed under additions and Kronecker products
* Define matrix exponentials
* Non-Hermitian "Hamiltonians" should probably be rejected?
* Define when two Hamiltonians have the same semantics
* Prove Hamiltonian associativity
* Prove that if Hamiltonians commute, swapping their order results in the same program

