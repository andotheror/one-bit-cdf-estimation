# How Many Bits Does It Take to Learn a Distribution Function?

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/one-bit-cdf-estimation.html) | [DOI](https://doi.org/10.5281/zenodo.25770189)

How many samples are needed to estimate a cumulative distribution function when each user sends just one bit?

For distributions on the unit interval, achieving Lévy error ε at constant confidence requires order ε^(−2) log³(1/ε) samples. Two batches of interval membership questions suffice, even for distributions with atoms. Fixing all intervals in advance raises the cost to order ε^(−3), while unrestricted binary questions attain the optimal rate without interaction. The lower bound uses smooth densities with narrow cumulative peaks that short messages have difficulty detecting simultaneously. The analysis also gives the dependence on the number of bits per user and the sharp sample complexity under local differential privacy.

Keywords: distribution function estimation, one-bit communication, interval queries, local differential privacy, Lévy distance
