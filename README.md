# Lattice Decoding Attack on Binary LWE

This project implements and experimentally verifies the core results of the paper:

**"Lattice Decoding Attacks on Binary LWE"**  
by Shi Bai and Steven D. Galbraith  
[CRYPTO 2013]  
[PDF Link:](https://eprint.iacr.org/2013/839.pdf)


## 📌 Description

The notebook `lattice decoding attack on binary lwe BG13.ipynb` implements the **lattice decoding attack** on Binary Learning With Errors (Binary-LWE), 
where the secret vector is chosen from `{0,1}^n` or `{−1,0,1}^n`. This code verifies the theoretical and experimental claims made in the paper regarding:

- The reduction of Binary-LWE to the inhomogeneous SIS (ISIS) problem
- Solving the corresponding Closest Vector Problem (CVP) using lattice embedding
- Use of lattice rescaling to improve decoding performance
- Comparison with standard previous lattice attacks by embedding technique

## 📌 Theoretical Background

The Binary-LWE problem is a variant of the standard LWE problem where the secret vector is sampled from a small set (e.g., `{0,1}^n`), 
making certain lattice attacks more effective. The core technique involves:

- Reformulating the LWE problem as an instance of the **ISIS** problem.
- Solving the resulting CVP via lattice embedding and reduction.
- Rescaling the lattice to exploit the small norm of the secret vector.
- Analyzing the **Hermite factor** and **lattice gap** to estimate attack complexity.

The notebook includes experiments validating these improvements.


