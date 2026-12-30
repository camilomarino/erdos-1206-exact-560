# Exact Sidon maxima among the first 560 cubes

**Camilo Mariño (@camilomarino) · Partial computational result for [Erdős #1206](https://erdosproblemaday.com/problem/1206)**

Let a(N) be the maximum size of a subset of {1,…,N} whose cubes have distinct sums over unordered pairs, including pairs with equal entries. We certify every a(N) for 1 ≤ N ≤ 560. In particular **a(500) = 395**, **a(512) = 405** and **a(560) = 441**. Neither the finite positive-density question nor its infinite variant is settled.

[Download the complete proof archive](https://github.com/camilomarino/erdos-1206-exact-560/releases/download/v1.0.0/erdos-1206-560.tar) · [Results and checksums](https://github.com/camilomarino/erdos-1206-exact-560/releases/tag/v1.0.0)

## Reproduction

Use the attached tar file, not GitHub's automatic source snapshot. On Linux with Python 3.12, a C++17 compiler and GNU coreutils, run the following in a fresh directory after downloading the tar file and its .sha256 sidecar.

```sh
sha256sum -c erdos-1206-560.tar.sha256
tar -xf erdos-1206-560.tar
cd erdos-1206-560
sh verify.sh
```

The check is offline. No optimizer, GPU or third-party Python packages are needed. The script checks the manifest, tests the decoder, regenerates both tables, compares them byte for byte and tests a deliberately corrupted copy of every certificate in memory. Expected final line: `PASS: 1..560`. The original audit in `trabajo/audit560.log` records 119 jumps, 2,118,007 leaves and 119 rejected modifications. The CSV columns give N, a(N), minimum exclusions, cumulative collision count and leaves at this jump. Zero leaves means the exclusion bound carries over.

## Why the certificates prove optimality

Write τ(N) = N − a(N). Two distinct pairs with the same sum cannot share a root by cancellation. Ordering their entries gives a < b ≤ c < d with b³ − a³ = d³ − c³. Grouping all positive differences and comparing every two representations therefore finds all collision rows, including possible diagonals. There are 676 rows through 560. An exclusion set must hit each row. The checker validates explicit exclusion sets and their prefixes in `compresion/base/table.json` and `testigos/`. These give upper bounds on τ.

For the converse, τ(0) = 0 and τ increases by at most one at each step and never decreases. At a proposed jump let K = τ(N−1). Any cover of size at most K must omit N from the exclusion set, since otherwise deleting N would cover the preceding prefix with at most K−1 exclusions. Fix x_N = 0 for binary exclusion indicators. Each branch splits on both assignments of a free indicator.

The checker builds valid rows Aᵢx ≥ bᵢ from collisions, previously certified prefixes dilated by positive integers, and cuts. For a cut it sums earlier rows, divides by two and rounds coefficients upward, which can only increase the left side for x ≥ 0. Integrality then permits rounding the right side upward.

A leaf gives nonnegative integer weights wᵢ. Put h = Σ wᵢAᵢ and B = Σ wᵢbᵢ. If F is the set fixed to one and U the free set, a negative remaining budget r = K − |F| closes the branch. Otherwise the maximum possible weighted left side under the budget is Σ over F of h plus the largest min(r, |U|) entries of h on U. A strict upper bound below B proves infeasibility. The checker uses integer arithmetic for this test. The C++ routine accelerates decoding. The validity of the proof does not depend on trusting floating-point search decisions.

## Scope and credit

This extends the [backlands420 table through 445](https://github.com/backlands420/erdos-1206-exact-to-443/tree/baaf0c9713b2381eb9a244b92978857e9f595fb9) by 115 indices, 446–560. We credit that work for the certificate approach and JSON format. The included proof trees also cover the initial range. See [thealex9817](https://erdosproblemaday.com/submission/tjvg7p), [OEIS A401479](https://oeis.org/A401479) and [Pinho](https://doi.org/10.5281/zenodo.25700509), who already attained 395 at 500. The contribution at 500 is the matching upper bound. No claim of global priority or independent human peer review is made.

OpenAI Codex (GPT-6 with GPT-6.3 Astra subagents) developed the computational workflow, wrote the checking code, ran the automated checks and prepared this report under the submitter's direction. The reported checks are computational. No manual verification of the full certificate chain is claimed.
