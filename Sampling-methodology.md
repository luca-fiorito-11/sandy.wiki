## Sampling from a multigroup covariance matrix

Given a multigroup covariance matrix **S** of size *m x m*, SANDY draws a _m x n_ matrix of independent and uncorrelated samples from a multivariate Normal distribution *N*(**0**, **1**) centered on a zero vector **0** and with the identity matrix **1** for covariance.

A linear operator **L** could be defined that, when applied to uncorrelated standard samples **Z** ~ *N*(**0**, **1**), converts them into **LZ** ~ *N*(**0**, **S**), with **S** being the desired covariance matrix.

The operator **L** does not affect the mean of the distribution, since

<p align="center">
<i>E</i>[<b>LZ</b>] = <b>L</b><i>E</i>[<b>Z</b>] = <b>0</b>.
</p>

Also, the linearity of the operator preserves the shape of the distribution.

Then, the covariance becomes

<p align="center">
<i>E</i>[(<b>LZ</b>)(<b>LZ</b>)<sup>T</sup>] = <b>L</b><i>E</i>[<b>Z</b><b>Z</b><sup>T</sup>]<b>L</b><sup>T</sup> =<b>LL</b> <sup>T</sup>,
</p>

since by definition _E_[**ZZ**<sup>T</sup>] = **1**.
Hence, the problem of sampling Normally distributed variables with a prescribed covariance matrix **S** reduces to finding **L** such that <b>L</b><sup>T</sup><b>L</b> = <b>S</b>.

By default SANDY calculates **L** by performing the Cholesky decomposition of **S**.
The Cholesky decomposition applies only to hermitian, positive definite matrices and returns a lower triangular matrix **L** that is unique, with real and positive diagonal elements.


Notice that, by definition, the properties of a covariance matrix are:
* it is symmetric;
* its positive definite.

However, it is not rare to find evaluations for which the covariance matrices have some negative eigenvalues.
Such situations are in contradiction with the definition of a covariance matrix and must be handled with care.
SANDY cannot investigate into the covariance evaluation process to identify the sources of this issue.
Therefore, it reconstructs an approximate covariance matrix <b>S</b><sup>'</sup> with the negative eigenvalues set to zero.
This assumption is acceptable for small negative eigenvalues that are likely to sprout from round-off or truncation processes.
For such cases it follows that <b>S</b><sup>'</sup> ~ <b>S</b>.
When the negative eigenvalues are large, <b>S</b><sup>'</sup> is not anymore a good approximation of <b>S</b>.
Then, the covariance matrix evaluation should be reconsidered as it does not satisfy the requirements for the Monte
Carlo sampling.

