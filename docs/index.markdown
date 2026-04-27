---
layout: spec
latex: true
---

# Lab 7: Quantum Phase Estimation

Submit to Autograder by 11:55 pm Thu 3/19

[Starter Code](https://eecs479.github.io/lab-7/starter_code.zip)

[Qiskit Tutorials](https://docs.quantum.ibm.com/)

## Quantum Phase Estimation

Happy (almost) Pi Day! You are on a quest to estimate the value of \(\pi\) (\(\sim 3.14\)). You have talked to your mathematician friends who have told you about the Leibniz formula, and your weird friend mentioned something about throwing hot dogs. But you know they are all thinking too small and decide to invest $10 billion in developing a quantum computer to estimate it for you.

To do so, you will construct a quantum phase estimation circuit. As discussed in lecture, if we set \(\lvert \Psi \rangle\) in the following circuit to be an eigenvector of the operator \(U\), the measurement at the end of the circuit will give you an encoding of the eigenvalue of \(\Psi\).

![Placeholder: Quantum phase estimation circuit with precision register, controlled-U powers, inverse QFT, and measurement](assets/images/image1.png)

More precisely, if \(U\lvert \Psi \rangle = e^{i\theta}\lvert \Psi \rangle\), then we will expect to measure an integer close to \((2^t \cdot \theta)/(2\pi)\), where \(t\) is the number of "precision" bits fed into the inverse Quantum Fourier Transform.

The Phase Gate multiplies the \(\lvert 1 \rangle\) state by \(e^{i\lambda}\). By setting \(\lambda\) to \(1\):

- \(\theta = 1\) radian
- \(\text{measurement} = \left\lfloor 2^t/(2\pi) \right\rfloor\)
- \(\pi \approx 2^t/(2 \cdot \text{measurement})\)

You can add a controlled phase gate using the `cp` method. Recall that \(U^{2^N}\) can be constructed as \(2^N\) \(U\) gates in sequence.

## Quantum Fourier Transform

As a reminder, here is a 4-bit QFT:

![Placeholder: 4-bit Quantum Fourier Transform circuit diagram](assets/images/image2.png)

You should follow this format and design a function to generate an arbitrary-sized QFT circuit. The controlled phase gates can again be added using the `cp` method (see above). Once you have done so, you can create an inverse-QFT circuit using the `inverse` function.

## Autograder Portion

For this assignment you are to implement the provided functions in `lab_7.py`. Your code must pass all the tests listed in `test.py`. The autograder will confirm if you are getting the points for the test cases. There are no hidden test cases.

## Note on Qiskit Deprecation Warnings

Qiskit will be deprecating the particular simulator used in this class. It is fine for this semester, but you may see a deprecation warning on newer Qiskit versions. You can suppress these warnings by setting:

```bash
export PYTHONWARNINGS="ignore::DeprecationWarning"
```
