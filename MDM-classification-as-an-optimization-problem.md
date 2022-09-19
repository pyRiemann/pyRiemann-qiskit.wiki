The MDM algorithm [@barachant_multiclass_2012] consists in finding the minimum distance between a trial and a class prototype before labeling the trial with class that is the closest to the trial. It is a decision optimization problem that can be solved using Qiskit's QAOA, at condition of 1) it is provided in the form of a docplex model and, 2) it is quadratic, unconstrained and, contains only binary variables.

The MDM algoritm, based on Log-Euclidian metric for example has the following expression [@zhao_convex_2019]: 

$$\arg \min w^{T}Dw - 2 Vec(\log Y) D$$

  * D - is the training data
  * w - the vector we are trying to optimize
  * Y - the new trial

with $\sum w_i = 1, w_i >= 0 \forall i$ and $D=[Vec(\log X_1)...Vec(\log X_N)]$, $Y$ being the trial and $X_i$ a class. 

The above is a quadratic optimization problem, however weights in the `w` vector are constrained continuous variables, thus complicating the use of the `IntegerToBinary` method.

Both training and classification are performed in one step and thus the inconvenience of this method is that the equation must be solved for each new trial that needs to be classified. While potentially slower this Quantum optimized version of the MDM algorithm could produce better results. 