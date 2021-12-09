## Quantum Computations

* Qubits?
* Unitary transforms?
* Semantics of quantum computation?
* Analog vs digital?

## Hamiltonian Simulations

Hamiltonian simulation methods are a widely studied area and have been used to efficiently simulate physical quantum systems 
and to construct quantum algorithms that rely on Hamiltonian dynamics. A Hamiltonian H(t) of a system is an operator that represents the total energy of a given quantum system.
The eigenvalue for a specific eigenstate of H(t) represent the energy of the state represented by the eigenstate.
We also require that H(t) is Hermitian to ensure the energies are real valued.

While the term *Hamiltonian simulation* can refer to different tasks,
in this project we are mainly interested in describing the time-evolution of a given physical system,
which also is determined by its Hamiltonian through Schrödinger's equation.
Namely, for a quantum state
![phi-t](http://chart.apis.google.com/chart?cht=tx&chl={\quad}|\phi(t)\rangle{\quad}),
we have
![schrodinger-eq](http://chart.apis.google.com/chart?cht=tx&chl={\quad}i\hbar|\phi'(t)\rangle=H(t)|\phi(t)\rangle{\quad}), 
where ![hbar](http://chart.apis.google.com/chart?cht=tx&chl=\hbar) is Planck's constant. Given the initial condition at time
![teq0](http://chart.apis.google.com/chart?cht=tx&chl={\quad}t=0{\quad}),
we can solve this differential equation to find the quantum state at any later time t. 

Hamiltonians can be time independent, or time dependent. In this work, we will only consider time-independent Hamiltonians. For time independent hamiltonians, the solution of the Schrodinger equation is
![sol-ti](http://chart.apis.google.com/chart?cht=tx&chl={\quad}|\phi(t)\rangle=e^{-iHt/\hbar}|\phi(0)\rangle{\quad}). 
A Hamiltonian H is efficiently simulatable if for any t > 0, &epsilon; > 0, there exists a polynomial-sized quantum circuit C such that
![sol-circuit](http://chart.apis.google.com/chart?cht=tx&chl={\quad}\mid|C-H(t)\mid|<\varepsilon{\quad}). In our work, we will formally prove 
properites of Hamiltonians and their efficient simulations. 

## Trotterization

Ugh......
