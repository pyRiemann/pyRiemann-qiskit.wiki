Results:

| Dataset | Pipeline | Evaluation | First n subjects | score | time | Comments |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| bi2012 | RG+LDA | MOABB WithinSession | 25 | 0.882 | 0.18 | n_components=10 |
| bi2012 | RG+QuantumSVM | MOABB WithinSession | 25 | 0.786 | 1119.10 | Qiskit Aer 0.13.1 (state vector), Qiskit ML 0.6.1,  shots=512, nfilter=2, PCA(n_components=5)|