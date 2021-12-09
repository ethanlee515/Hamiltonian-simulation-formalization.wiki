# Formalizing Hamiltonian Programs

TODO

## Syntax

Hamiltonian evolutions can be specified using a simple domain-specific language.
We first describe its syntax through an example, then we present its formal grammar.

The following is a valid Hamiltonian simulation program:

```
Site
    fock "F1"
    qubit "Q1"
    qubit "Q2"
    qubit "Q3" ;
Hamiltonian
    ( "H1" : R1 , "Q1" > X * "Q2" > Z + "Q3" > Y )
    ( "H2" : R1 , "Q2" > Y )
    ( "H3" : R1 , "F1" > c )
```

A program contains two sections: *Site* and *Hamiltonian*.
In our *Site* section, variables are declared. In this example, we have `F1` of type fock, as well as `Q1`, `Q2`, and `Q3` of type qubit.
In the *Hamiltonian* section, the desired physical evolution is specified.
In our example, we have three Hamiltonians, <!-- google charts LaTeX workaround; you hate to see it -->
* ![H1](http://chart.apis.google.com/chart?cht=tx&chl={\quad}H_1=\mathsf{I}{\otimes}\mathsf{X}{\otimes}\mathsf{Z}{\otimes}\mathsf{I}%2B\mathsf{I}{\otimes}\mathsf{I}{\otimes}\mathsf{I}{\otimes}\mathsf{Y}{\quad})
* ![H2](http://chart.apis.google.com/chart?cht=tx&chl={\quad}H_2=\mathsf{I}{\otimes}\mathsf{I}{\otimes}\mathsf{Y}{\otimes}\mathsf{I}{\quad})
* ![H3](http://chart.apis.google.com/chart?cht=tx&chl={\quad}H_3=c{\otimes}\mathsf{I}{\otimes}\mathsf{I}{\otimes}\mathsf{I}{\quad})

which are applied for one unit of time each.

## Formal grammar

* `A`: identifier
* `z`: complex number
* `r`: real number
* `t`: positive real number.

```
Type := "qubit" | "fock"
Operator := Id | X | Y | Z | a | c
Declaration := (T A)*
Scalar := S_1 + S_2 | S_1 * S_2 | S_1 - S_2 | S_1 / S_2 | exp(S) | cos(S) | sin(S) | z | r
TIH := M_1 + M_2 | M_1 * M_2 | S * M | A.O
TIH_Sequence := (A : t, M)*
Program := "Site" Declaration; "Hamiltonian" TIH_Sequence
```

## Semantics

We aim to prove when different Hamiltonians have the same semantics, that is, when they have the same effect on any given state.
In particular, if `H_1` and `H_2` commute, then `(H_1: t_1) (H_2: t_2)` and `(H_2: t_2) (H_1: t_1)` have the same semantics. 

One challenge will be representing matrix exponentials. We plan to define this symbolically (since the formal definition requires an infinite sum) and state valid rewrite rules that respect Schrödinger's equation.

## Methodology

Recursive descend parser

Took approach of ImpParser (TODO link)
