The MDM algorithm calculates a "mean" in its "training" phase for each class. This is computing the barycenter of all covariance matrices (that represent the input signal) for each class. The idea is to formulate the calculation of the mean as an optimization problem. A quantum optimized "mean" can provide a better classification performance, especially in cases where classical computation fails.

To calculate the mean we need to select a "distance" and provide an optimizer:
* for the distance we provide a convex model based on frobenius distance (python method `fro_mean_convex`). To test this convex model, we also provide a wrapper of the classical optimizer [CobylaOptimizer](https://qiskit.org/documentation/stubs/qiskit.algorithms.optimizers.COBYLA.html) (available in Qiskit).
* for the optimizer `pyRiemann-qiskit` relies on Qiskit implementation of QAOA (Quantum Approximate Optimization Algorithm). 

`pyRiemann-qiskit` provides a wrapper around QAOA optimizer (class `NaiveQAOAOptimizer`) that rounds covariance matrices to a certain precision and converts each resulting integer to binary. The implementation is based on Qiskit’s `IntegerToBinary`, a bounded-coefficient encoding method. However, QAOA is limited to te solving of QUBO problems, that is, problems with unconstrained and binary variables only. _Binary variables_ means that a matrix can contain only 0 and 1 as values.

The complexity of the QAOA optimizer raises as a function of the size of covariance matrices and the upper-bound coefficient. The size of the covariance matrices depends on the number of input channels in the input time epoch, as well as the dimension reduction method which is in place. The upper-bound coefficient also has an impact on the final size of the covariance matrices. If all variables inside a matrix are integers that can take only 4 values, they can be represented by only 2 bits. The size of the matrix will only be twice larger. However, a high upper bound implies a higher number of qubits to hold the variables inside a matrix (and therefore the final size of the binary matrix will be impacted).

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

If the MDM method is supplied with "convex" metric it will automatically use the `fro_mean_convex` method for computing the mean.
The default optimizer for the `fro_mean_convex` method is the Cobyla optimizer.

# Example with QuantumMDMWithRiemannianPipeline

You can also use the QuantumMDMWithRiemannianPipeline pipeline :

```
QuantumMDMWithRiemannianPipeline(
    convex_metric="mean", quantum=True
)
```

Which is an equivalent of the pipeline below:

```
make_pipeline(
     XdawnCovariances(nfilter=1, estimator="scm", xdawn_estimator="lwf"),
     Whitening(dim_red={"n_components": 2}),
     MDM(metric={"mean": "convex", "distance": "euclid"})
)
```
The pipeline does:
* XDawn is a method for pre-processing the input data to covariances matrices that is designed to improve the signal to signal + noise ratio 
* [Whitening](https://pyriemann.readthedocs.io/en/latest/generated/pyriemann.preprocessing.Whitening.html) for unsupervised dimension reduction (similar to PCA, but for SPD matrices)

In order for the pipeline to be executed on real quantum computer we need to optimize the number of used qubits. 

The number of qubits depends on 2 factors:
* the size of the matrices being processed
* the encoding of the matrices which is required for the QAOA

The size of the square matrix in the pipeline is:
- 4 x 4 (`nfilter * 4`) after XdawnCovariances because 1 filter x 4 = size of 4 for the matrix 
- 2 x 2 after Whitening (because `n_components` is 2)
The number of components has to be lower than the number of columns or rows of the covariance matrices.

When QAOA is selected as an optimizer (quantum simulation or real quantum), 
the optimizer also applies an additional modification to the size of the matrix.
The size of the matrix then depends on the `upper_bound` parameter passed to the `NaiveQAOAOptimizer` optimizer.
To find the resulting matrix size, you have to:

1) Convert the `upper_bound` to binary. By default `upper_bound` is 7, that is, 111.
2) Then you take the number of digits (111 = 3 digits).
3) You multiply the number of elements in the matrix after Whitening by the number of digits: 

```
total_number_elements = elements_after_whitening * digits
```

So here:

```
total_number_elements = 2 x 2 x 3 = 12
```

The table below gives some of the possible combinations.

**Important** you may want to check the total number of elements before running on true quantum backend.
The number of qubit in the quantum backend has to match or be greater than the number of elements.


xdawn filter | size of covariance matrix | whitening components | size after whitening | upper_bound | binary representation | nb qubit by element | nb total element
-- | -- | -- | -- | -- | -- | -- | --
1 | 4x4 | 2 | 2x2 | 1 | 10 | 2 | 8
  |   |   |   | 2 | 10 | 2 | 8
  |   |   |   | 7 | 111 | 3 | 12
  |   | 4 | 4x4 | 1 | 1 | 1 | 32
  |   |   |   | 2 | 10 | 2 | 64
  |   |   |   | 7 | 111 | 3 | 96








