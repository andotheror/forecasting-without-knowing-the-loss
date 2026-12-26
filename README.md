# The Price of Forecasting Without Knowing the Loss

How well can one forecast serve users who score different events with different proper losses?

We compare regret with the minimax regret for each loss separately. The analysis covers uncertain horizons and gives a bounded strictly proper loss for which the Laplace-smoothed Dirichlet forecaster loses a factor of at least order log log T along a subsequence. For multiclass online forecasting, a user may evaluate the total probability assigned to any subset of labels. When the horizon is at least the number of labels, the optimal competitive ratio for elementary cost-sensitive decisions grows as the cube root of the label count, while allowing all bounded binary proper losses increases the price. The upper bound uses independent gamma counts with deterministic reserves to hedge against labels that have yet to appear.

[Read the paper](main.pdf) · [DOI](https://doi.org/10.5281/zenodo.25622422) · [Abstract](https://andotheror.github.io/p/the-price-of-forecasting-without-knowing-the-loss.html) · [Previous PDF](main_old_20261222.pdf)

Topics: multiclass forecasting, binary events, proper losses, minimax regret.

AI assisted with developing mathematical results, proofs, and manuscript preparation.
