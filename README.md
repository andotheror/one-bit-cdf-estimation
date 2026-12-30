# How Many Bits Does It Take to Learn a Distribution Function?

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/one-bit-cdf-estimation.html) | [DOI](https://doi.org/10.5281/zenodo.25775751)

How many samples are needed to estimate a cumulative distribution function when each user sends just one bit?

For laws on the unit interval and Lévy error ε at constant confidence, two batches of interval membership questions attain the optimal binary sample size of order ε^(−2) log³(1/ε). Fixing the intervals in advance raises the cost to order ε^(−3), although unrestricted fixed binary questions remain optimal. For b bits per observation and H = log(1/ε), the sample penalty relative to raw observations is of order 1 + H³/2ᵇ with interaction and 1 + H/b + H³/2ᵇ without it. A separate bound quantifies how many boundaries each question needs. The lower bounds allow smooth densities close to uniform.

Keywords: distribution function estimation, one-bit communication, interval queries, local differential privacy, Lévy distance
