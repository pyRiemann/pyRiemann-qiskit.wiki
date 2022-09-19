The MDM algorithm calculates a "mean" in its "training" phase for each class. This is computing the barycenter of all covariance matrices that represent the input signal epochs. The idea is to formulate the calculation of the mean as an optimization problem.

To do that the PyRiemann-qiskit relies on Qiskit implementation of QAOA (Quantum Approximate Optimization Algorithm). But QAOA is limited to the solving of QUBO problems, that is, problems with unconstrained and binary variables only. Binary variables means that a matrix can contain only 0 and 1 as values.

To calculate the mean we need to select a "distance" and provide an optimizer. We provide a convex model based on frobenius distance (python method fro_mean_convex), as well as a wrapper around QAOA optimizer (class NaiveQAOAOptimizer) that round covariance matrices to a certain precision and convert each resulting integer to binary. The implementation is based on Qiskit’s IntegerToBinary, a bounded-coefficient encoding method.

Complexity of the QAOA optimizer raises as a function of the matrix size and the coefficient, and hence it is best adapted to covariance matrices having a limited number of channels, with naturally bounded and “differentiable” values.

Here is an example code:

```python
metric = {
'mean': "convex",
'distance': "convex"
}

distance_methods["convex"] = lambda A, B: np.linalg.norm(A - B, ord='fro')

clf = make_pipeline(XdawnCovariances(), MDM(metric=metric))
skf = StratifiedKFold(n_splits=5)
n_matrices, n_channels, n_classes = 100, 3, 2
covset = get_covmats(n_matrices, n_channels)
labels = get_labels(n_matrices, n_classes)

score = cross_val_score(clf, covset, labels, cv=skf, scoring='roc_auc')
assert score.mean() > 0
```


