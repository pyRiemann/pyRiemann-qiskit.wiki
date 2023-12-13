Results:

| Dataset | Pipeline | Evaluation | First n subjects | score | time | Comments |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| bi2012 | RG+LDA | MOABB WithinSession | 25 | 0.882126 | 0.187925 | |
| bi2012 | RG+QuantumSVM | MOABB WithinSession | 25 | 0.786247 | 1119.104370 | Qiskit Aer 0.13.1 (state vector), Qiskit ML 0.6.1,  shots=512, nfilter=2, PCA(n_components=10)|