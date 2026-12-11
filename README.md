Quantum Coin Toss Simulator Using Qiskit
Project level
Basic
Aim
To simulate a fair coin toss using a single qubit and demonstrate quantum superposition and measurement.
How it works
1. A quantum circuit is created with one qubit and one classical bit.
2. The Hadamard (H) gate puts the qubit into an equal superposition of |0> and |1>.
3. Measurement converts the quantum state into a classical result.
4. The simulator repeats the experiment for the requested number of shots and counts the results.
In this project, 0 is labelled Heads and 1 is labelled Tails. The outcomes are ideally close to 50% each over many repetitions, but the exact counts vary.
Requirements
- Python 3.9 or later
- Qiskit
- Qiskit Aer
Installation
Open a terminal in this folder and run:
python -m pip install -r requirements.txt
Run
python quantum_coin_toss.py
Enter a positive number such as 1000 when prompted.
Expected output
The program displays the number and percentage of Heads and Tails, plus the quantum circuit. Your exact results will be different each run.
Concepts demonstrated
- Qubit
- Superposition
- Hadamard gate
- Quantum measurement
- Probability
Limitation
This is a simulation on a classical computer using Qiskit Aer. It does not run on a real quantum processor.
Student note
Understand the purpose of each line and be prepared to explain why the Hadamard gate is used and why repeated measurements give slightly different counts.
