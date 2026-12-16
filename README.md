# LatticeParamOpt | Lattice Parameter Optimizer

Given a security target and a set of design constraints, which lattice parameters meet both? LatticeParamOpt automates this search for Learning With Errors (LWE) and Short Integer Solution (SIS), including their ring and module variants (RLWE, MLWE, RSIS and MSIS).

I built this command-line tool for my bachelor’s thesis on post-quantum cryptography at Paderborn University, [Computing Secure and Efficient Parameters for Lattice-Based Cryptographic Schemes](Gubenko_Thesis_Computing%20Secure%20and%20Efficient%20Parameters%20for%20Lattice-Based%20Cryptographic%20Schemes.pdf).

## Research contribution

A hardness proof describes how a problem scales. Choosing a dimension, modulus and noise distribution for an implementation also requires estimates for concrete instances. I used [Albrecht’s Lattice Estimator](https://github.com/malb/lattice-estimator) to work backwards from the target cost of an attack.

Estimator calls took most of the runtime in my experiments. I designed an **adaptive windowed search** to limit those calls. [Microsoft’s Z3 SMT solver](https://github.com/Z3Prover/z3) looks for a candidate within a bounded range for each parameter. When no candidate fits, the ranges expand. When an attack falls below the target, its cost estimate guides the next adjustment.

Once a candidate meets the target, an optional **bounded binary search** tries smaller values one parameter at a time. Each step checks the constraints and estimates the attack costs again. This local search does not guarantee a global optimum.

## What refinement changes

In the LWE example from **Listing 4.3.4, p. 41**, all six estimates stayed above the 50-bit target. BDD had the lowest cost in both cases.

| Search stage | Dimension `n` | Modulus `q` | Noise parameter `t` | Lowest estimate |
| --- | ---: | ---: | ---: | ---: |
| Initial search | 161 | 700 | 2 | 57.7 bits |
| After refinement | 141 | 500 | 2 | 54.3 bits |

The method speeds up selection compared with testing candidates by hand. For a fixed setup, the search is deterministic. Its output shows the search windows, candidates and estimates behind each adjustment.

The targets in these examples are deliberately small. The results depend on the estimator version, cost models and attacks considered.

## Run the examples

Use Git and a Python environment with SageMath, SymPy and `z3-solver`. The thesis recommends Python 3.10. In a Unix shell, clone both repositories into the same directory and copy the contents of [`program/`](program/), including the CSV files, into the estimator checkout.

```bash
git clone https://github.com/Kostimbus/LatticeParamOpt.git
git clone https://github.com/malb/lattice-estimator.git
cp -R LatticeParamOpt/program/. lattice-estimator/
cd lattice-estimator
```

### Compare the two LWE search stages

```bash
python3 finder.py LWE -bit 50 -n n -q q -t t
python3 finder.py LWE -bit 50 -n n -q q -t t --enable-refine --bit-sec-margin 8
```

The values after `-n`, `-q` and `-t` name the variables. The 8-bit margin controls when refinement starts. The target stays at 50 bits.

### Minimize the module rank in MLWE

```bash
python3 finder.py MLWE -bit 40 -N N -n n -d d -q q -t t \
  -c "n % 2 == 0" -c "d > 1" -c "d < 10" -opt d
```

Each `-c` adds a constraint. Here, `n` must be even and the module rank `d` must lie between 2 and 9. In **Listing 4.3.3, p. 39**, adding `-opt d` reduced the rank from 9 to 2. The ring dimension rose from 12 to 54, keeping the total dimension at `N = n × d = 108`.

For multiple objectives, repeat `-opt` and set `--opt-priority` to `lex` (lexicographic, the default), `pareto` or `box`. Use only trusted expressions for constraints and objectives.

### Large domains and nonlinear constraints

```bash
python3 finder.py LWE -bit 50 -n n -q q -t t --enable-big --enable-refine --bit-sec-margin 8
```

For LWE, `--enable-big` raises the upper bound on `q` to $2^{500}$. This example uses a wider search domain than the thesis run above.

Use `-c "is_prime(q)"` for a prime modulus or `-c "is_power_of_two(n)"` for a power-of-two dimension. The solver uses a finite list of powers of two and a piecewise linear approximation for `log2`. A separate primality check rejects composite candidates.

Run `python3 finder.py LWE --help` for the full list of LWE options.

## Explore the LWE plots

I evaluated **770 parameter sets** across **seven attacks**. The grid combines 11 dimensions, 10 moduli and 7 values of the centered binomial noise parameter. This experiment used a sparse ternary secret and produced 5,390 estimates. The refinement example above uses six attacks.

Download an HTML file from [`interactive_lwe_plots/`](interactive_lwe_plots/) and open it in a browser to rotate the Plotly view and inspect individual points. The directory also contains the underlying grids as `.pkl` files.

### How the parameters affect different attacks

![Estimates for Arora-GB, BKW, uSVP, BDD, dual and dual hybrid](interactive_lwe_plots/matplotlib_3d_summary.png)

The six panels use separate color scales. For example, at `n = 250` and `q = 300`, increasing `t` from 2 to 8 raised the Arora-GB estimate from 66.0 to 175.9 bits. The BKW estimate barely moved, from 70.1 to 70.2 bits.

### Primal hybrid

![Primal hybrid estimates on the same LWE grid](interactive_lwe_plots/primal_hybrid_matplotlib_3d_summary.png)

Primal hybrid estimates ranged from **39.9 to 179.2 bits**. The color scale spans all seven attacks, so its upper end exceeds the highest estimate for primal hybrid.

See [the six-attack comparison](program/plotting_beta.py), [the primal hybrid calculation](program/plotting_pr_h.py) and [the shared color scale](program/replotting_pickle.py) for the plotting code.

## License

See [LICENSE.md](LICENSE.md) for the noncommercial use and attribution terms.
