

⚛️ Quantum Random Number Generator Using Qiskit

Exploring quantum superposition and measurement randomness through an 8-qubit circuit, statistical benchmarking, and visual comparison with a classical pseudo-random generator.

📌 Project Overview

The Quantum Random Number Generator (QRNG) is a Python-based project that demonstrates quantum randomness through superposition and measurement.

Using Qiskit, the project builds an 8-qubit quantum circuit, applies Hadamard gates ($H$) to place every qubit in an equal superposition, and measures the results on the Qiskit Aer
simulator. The generated binary outcomes are then analysed and compared side-by-side against a classical pseudo-random number generator (PRNG).

🎯 Objectives
🧠 Understand qubits and quantum superposition.
🔄 Implement Hadamard gates using Qiskit.
🎲 Generate binary measurement outcomes using a quantum circuit.
📊 Analyse the distribution of zeros (0) and ones (1).
⚖️ Compare simulated quantum measurements with classical pseudo-random numbers.
🔍 Understand the limitations of quantum simulation.
🔬 Quantum Computing Concepts
1️⃣ Qubits

A qubit is the basic unit of quantum information. Unlike a classical bit, which must be either 0 or 1, a qubit can exist in a linear combination (superposition) of both states until it is measured.

2️⃣ Superposition

Superposition allows a qubit to hold non-zero probability amplitudes for both computational basis states (|0⟩ and |1⟩) simultaneously.

3️⃣ Hadamard Gate ($H$)

The Hadamard gate transforms the initial ground state $\vert{}0\rangle$ into an equal superposition:

$$H\vert{}0\rangle = \frac{\vert{}0\rangle + \vert{}1\rangle}{\sqrt{2}}$$

For an ideal measurement, the probabilities of obtaining 0 and 1 are each 50%.

4️⃣ Quantum Measurement

Measurement converts a quantum state into a definite classical bit—either 0 or 1—collapsing the superposition.

🧰 Tools and Technologies
Category	Tool / Library	Version / Notes
🐍 Language	Python	Core implementation
⚛️ Quantum SDK	Qiskit	2.6.3
🖥️ Simulator	Qiskit Aer	0.18.4
📈 Visualisation	Matplotlib	Charts & plots
☁️ Environment	Google Colab	Execution & notebook
⚙️ Methodology
[8 Qubits |0⟩] ──► [Hadamard Gates (H)] ──► [Measurement (Z-Basis)]
                                                     │
                                                     ▼
                                     [Qiskit Aer Simulator • 1,024 Shots]
                                                     │
                                                     ▼
                        [8,192 Quantum Bits]  ◄──►  [8,192 Classical PRNG Bits]
                                                     │
                                                     ▼
                          [Probability Analysis • Chi-Square Test • Charts]
Create an 8-qubit quantum circuit.
Apply Hadamard gates to all eight qubits.
Measure all qubits in the computational basis.
Execute the circuit using the Qiskit Aer simulator.
Collect 1,024 measurement shots.
Count individual 0 and 1 bits across all outcomes.
Generate an equally sized classical random-bit sample.
Compare both distributions using probabilities and chi-square ($\chi^2$) statistics.
Visualise the results.
📐 8-Qubit Circuit Preview
q_0: ──[ H ]──[ M ]──
q_1: ──[ H ]──[ M ]──
q_2: ──[ H ]──[ M ]──
q_3: ──[ H ]──[ M ]──
q_4: ──[ H ]──[ M ]──
q_5: ──[ H ]──[ M ]──
q_6: ──[ H ]──[ M ]──
q_7: ──[ H ]──[ M ]──
📊 Experimental Results

Each quantum shot measures 8 qubits, so 1,024 shots produce 8,192 measured bits.

Metric	⚛️ Quantum Simulator	💻 Classical Generator
Total bits	8,192	8,192
Zeros (0)	4,141	4,120
Ones (1)	4,051	4,072
Probability of 0	50.55%	50.29%
Probability of 1	49.45%	49.71%
Chi-square statistic ($\chi^2$)	0.9888	0.2813
Visual Balance Snapshot
Quantum Simulator : 0 [██████████          ] 50.55%  |  1 [██████████          ] 49.45%
Classical PRNG    : 0 [██████████          ] 50.29%  |  1 [██████████          ] 49.71%
Ideal Target      : 0 [██████████          ] 50.00%  |  1 [██████████          ] 50.00%
📝 Observations
Both generators produced nearly balanced distributions of zeros and ones.
The quantum simulator's results were close to the expected 50:50 probability.
The classical generator also produced a nearly balanced distribution.
The chi-square statistics ($\chi^2$) describe the deviation from the expected equal distribution.

Note: These observations do not establish that either generator is truly random or cryptographically secure.

⚠️ Challenges and Limitations
🛠️ Installing and configuring Qiskit and Qiskit Aer in Google Colab.
🧩 Understanding the difference between quantum states and classical measurement results.
🔢 Comparing individual measured bits rather than complete 8-bit outcomes.
💻 The experiment uses a simulator rather than physical quantum hardware.
🔄 The classical generator is a pseudo-random number generator (PRNG).
📉 A frequency-balance test alone cannot establish randomness or cryptographic security.
🏁 Conclusion

This project demonstrates the practical implementation of quantum superposition and measurement using Qiskit.

An 8-qubit circuit was executed for 1,024 shots, producing 8,192 measured bits. Comparing the observed distribution with an equally sized classical pseudo-random sample helped illustrate how quantum circuits generate measurement outcomes and how statistical analysis can evaluate their balance.

🚀 Future Scope
[ ] Real Hardware Execution: Run the circuit on physical quantum processors.
[ ] Scaling Up: Increase the number of qubits and measurement shots.
[ ] Deeper Testing: Perform additional statistical randomness tests.
[ ] Physical Quantum Devices: Explore quantum random number generation with real quantum entropy sources.
[ ] UI Layer: Develop a simple graphical interface for generating and analysing results.
▶️ How to Run
Open the notebook in Google Colab.
Install the required libraries:
%pip install qiskit qiskit-aer matplotlib pylatexenc
Restart the runtime if required.
Run the notebook cells in order.
View the circuit diagram, measurement results, and comparison chart.
👤 Project Details
Field	Information
Project Type	Individual Quantum Computing Internship Project
Level	Beginner / Intermediate
Author	Mukthapuram Varun Teja
Platform	Google Colab

Disclaimer: This project is an educational simulation of quantum measurement. It does not claim to provide physical quantum entropy or a cryptographically secure random-number source.
