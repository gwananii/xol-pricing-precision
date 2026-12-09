# Credibility for excess-of-loss layers from a loss count: code and results (version 2.9.0)

This package reproduces every table and figure of the paper
"Credibility for Excess-of-Loss Layers from a Loss Count: The Bias of
Uncertainty Weights and a Bayesian Benchmark" (Journal of Risk and Financial Management) and of its online supplement.
The public data files (about 30 MB) are downloaded on first use into
`validation/xol_data/`.

## Folders

* `validation/` - the code of version 1.1.0 (unchanged): GPD fitting, the
  functions for kappa, and every table and figure of the validation of the
  precision measure (paper: Table 1, Figure 1; supplement Table S23 and
  Part B). Run `python xol_tables.py --paper` and the three
  `make_paper_figure*.py` scripts, as described in
  `validation/HOW_TO_RUN.txt`. `results_reference/` holds the reference
  output of that code.
* `credibility/` - the second-order precision measure and the credibility
  study (paper Sections 3.3 to 6; supplement Part A). Run, from inside
  `credibility/` (table numbers are those of the paper and supplement):

      python check_bias.py 1         > logs/check_bias.txt        # Sec. 3.3, A4
      python check_kappa2.py 4000 2  > logs/check_kappa2.txt      # Sec. 3.3, Table S11
      python check_threshold.py 4000 5 > logs/check_threshold.txt # Table S12
      python cred_table.py           > logs/cred_table.txt        # Tables 2, S24
      python sim_v2.py 200 11 20     > logs/sim_J20_seed11.txt    # Tables 3, 5, S3, S4, S13
      python sim_v2.py 200 12 10     > logs/sim_J10_seed12.txt    # Tables S1-S2, S5, S15, S25
      python sim_bias_decomp.py 200 11 20 > logs/sim_bias_decomp_J20.txt  # Tables 4, S42
      python sim_bias_decomp.py 200 12 10 > logs/sim_bias_decomp_J10.txt  # Table S14
      bash run_bayes2.sh             # Tables 6, S28 -> logs/sim_bayes4_J20.txt
      bash run_bayes_link.sh         # Sec. 5.4, Tables 7, S29 -> logs/sim_bayes_link_J20.txt
      python kappa_shape_share.py    > logs/kappa_shape_share.txt  # Sec. 4.5 shape share
      bash run_threshold.sh          # Sec. 5.5, Tables S31, S34-S36 -> logs/sim_threshold_J20.txt
      bash run_threshold_mix.sh      # Sec. 7.2, Tables S32-S33 -> logs/sim_threshold_mix_J20.txt
      bash run_unequal.sh            # Sec. 5.2, Tables S44-S46 -> logs/unequal/, logs/equal/
      python kappa_range.py > logs/kappa_range.txt   # Sec. 3.2, range of kappa (closed form)
      python real_v2.py 200 7        > logs/real_seed7.txt        # Tables 8, S8, S26
      python real_v2.py 200 8        > logs/real_seed8.txt        # Tables S9-S10, S27
      python real_summary.py         > logs/real_summary.txt      # Tables S6-S7
      python tower.py 100 31         > logs/tower_seed31.txt      # Tables S19-S22
      python sim_robust.py 100 13 20 > logs/sim_robust_J20_seed13.txt  # Table S16
      python raw_direction.py 100 17 > logs/raw_direction.txt     # Table S17
      python tau_by_layer.py         > logs/tau_by_layer.txt      # Table S18
      python get_cas_data.py         # downloads CASdatasets files to cas_data/
      python norfire_check.py        > logs/norfire_check.txt     # Sec. 6.1 price-index check
      cd texas                        # Section 6.3, Tables 9, S38-S41; see texas/README.md
      python get_texas_closed_claims.py   # downloads the Texas closed-claim files
      python texas_backtest.py <csv> 1988-1996 200 41 > logs/tx_1988-1996_seed41.txt  # and 1998-2008, seed 42
      python limits_check.py <csv>   > logs/limits_check.txt      # Sec. 6.3 policy limits
      python texas_oot.py <csv> 1988-1996 1998-2008 51 > logs/oot_1988-1996_to_1998-2008.txt  # Table 10;
      #   also 1988-1992 1993-1996 and 1998-2002 2003-2008 (seed 51)
      cd ..
      bash run_threshold_real.sh <csv>   # Sec. 5.5, Table S37 -> logs/thresh_real/
      # Two-stage, robust and collapse-guard columns (Tables S30, S43; Sec. 5.2):
      # the same real_v2.py and texas_backtest.py runs, copied to logs/pp/,
      # logs/robust/ and logs/guard/
      python make_tables.py          # writes out/tables_cred.md
      python make_cred_figure.py     # writes out/FigureC.png/.pdf (Figure 2)

  `kappa2.py` computes the second-order factor lambda (Proposition 1);
  `cred_core.py` holds the estimators and blends, including the refinements
  of Section 5.3 (winsorized tau2, posterior-mean premium, balance
  correction); `bayes_core.py` holds the hierarchical Bayesian GPD model
  (NumPyro, NUTS). `run_bayes2.sh` runs `sim_bayes2.py` for each loss
  distribution (Lomax, Burr), heterogeneity level and sample size
  separately (two at a time; seed 21, two chains per fit, each cell seeded
  on its own), writes one log per cell to `logs/bayes4/`, and collects them
  in `logs/sim_bayes4_J20.txt`; it takes about four hours on two cores.
  Each other simulation run takes about one hour on one core, each backtest
  run about twenty minutes. `run_bayes_link.sh` (18 cells) takes about a quarter of an hour, and
  `run_threshold.sh` (48 cells) about half an
  hour on two cores; `real_v2.py` and `texas_backtest.py` take an optional
  third (fifth) argument, the GPD threshold quantile, and without it
  reproduce the runs of the paper exactly; their two-stage columns
  (KC-PP, KC-PPWG; Table S30) are written by the same runs and copied to
  `logs/pp/`. The refinements draw no random numbers, so
  adding them left every other result of `sim_v2.py` and `real_v2.py`
  unchanged.
  `logs/` holds the output used in the paper. `logs/first_order/` holds the
  same simulation and backtest runs with the first-order within variance
  (compared in Section 5.2), `logs/floor1pct/` the earlier first-order
  run with a floor of 1% (supplement Section A7), and `logs/superseded/` the
  earlier single-chain Bayesian comparison (`sim_bayes.py`), which the
  two-chain comparison replaces.

## Where the validation output appears now

The validation code keeps the table numbers of the earlier manuscript in its
file names. In the paper and supplement they are:

| File in `validation/results_reference/` | Now |
|:--|:--|
| table2.csv | Table 1 of the paper |
| tableC1_kappa_any_gpd.csv | Table S23 |
| table3_kappa_body.csv | Table S47 |
| table4_decomposition.csv | Table S48 |
| table5_6_data.csv | Tables S49 and S50 |
| table7_lomax.csv | Table S51 |
| table8_beyond_lomax.csv, table8_all_settings.csv | Table S52 |
| table9_S5_gpd_vs_bc.csv | Tables S53 and S68 |
| table10_real_data.csv | Table S54 |
| table11_formula_vs_bootstrap.csv | Table S55 |
| table12_subsampling.csv | Table S56 |
| table13_expA.csv, table13_designs.csv | Table S57 |
| table14_grid_stability.csv | Table S58 |
| table15_methods.csv | Table S59 |
| table16_rules.csv | Table S60 |
| table17_averaging.csv, table17_paired_differences.csv | Table S61 |
| table18_bootstrap.csv | Table S62 |
| table19_threshold_stability.csv | Table S63 |
| tableS1_entropy.csv ... tableS4_trimmed_tpw.csv | Tables S64 to S67 |
| Figures 2, 3, 4, 5, S1, S2 of the validation code | Figures S1, S2, S3, S4, S5, S6 of the supplement |

## Version history

* 2.9.0 (9 December 2026): release for the submission to the Journal of Risk
  and Financial Management. Adds `kappa_range.py` (the range of kappa over
  1,800 Lomax settings quoted in Section 3.2, `logs/kappa_range.txt`);
  corrects the map of validation output to supplement table numbers below;
  no change to any other code or result.
* 2.8.0: unequal portfolio sizes and the collapse guard (`sim_unequal.py`,
  `run_unequal.sh`), the out-of-time test (`texas/texas_oot.py`), guard
  columns in the backtests.
* 2.7.0 and earlier: the credibility study and, in `validation/`, version
  1.1.0 of the precision study.

## Requirements

Python 3.10 or later; see `requirements.txt`. Install with
`pip install -r requirements.txt` in a fresh virtual environment.

## Licence and citation

MIT licence (`LICENSE`). To cite, see `CITATION.cff`
(concept DOI 10.5281/zenodo.24443766, which covers all versions).
