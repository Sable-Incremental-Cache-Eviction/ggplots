---
name: stress-test-trace
description: Build or modify the sustained-churn figures (bm-time-series-stress-test.ipynb, bm-time-series-stale-pkts.ipynb and the 24-hour TTE CDF bm-tte-cdf.ipynb). Use when changing the run length, slot size, update mix, seed, arrival process, traffic regime or axes of those plots, or when answering whether Sable's gates and propagation timer cause delayed convergence, oscillation or catch-up spikes. Covers the eviction-thread model, where every input comes from, and rendering limits that are easy to get wrong.
---

# The sustained-churn figures

Three notebooks share one model (measured inputs → slotted arrivals → eviction-thread
simulation) and differ only in what they plot. Each is self-contained: the model cells
are copied, so a model change must be made in all three. Diff the model cells across
them before editing.

| notebook | figure | shows |
|---|---|---|
| `bm-time-series-stress-test.ipynb` | `generated/bm_time_series_stress_test.pdf` | a 60 s exemplar as a TTE pulse train (pulse width and height both equal the TTE) |
| `bm-time-series-stale-pkts.ipynb` | `generated/bm_time_series_stale_pkts.pdf` | the same 60 s run; y is the stale-processed packet rate at 100 Gbps on a log axis |
| `bm-tte-cdf.ipynb` | `generated/bm_tte_cdf.pdf`, `generated/bm_tte_cdf_fit.pdf` | 24 h; ECDF of TTE for Iterative, Sable (-Gate, -Prop) and Sable; the `_fit` companion draws a kernel-smoothed CDF fitted to the same points |

## What the model answers

Under sustained churn (frequent updates plus heavy slow-path traffic), do the early-exit
gates and the propagation timer cause delayed convergence, oscillation or catch-up
spikes?

**It is an analytical projection, not a measurement.** It replays measured per-update
costs through a model of Sable's single, synchronous eviction thread. Caption the
figures as a projection. Every input is read from Sable's results or `data/`; no
constant is invented.

## The model

The eviction thread is a single FIFO server. An **update** costs its pattern's measured
gated step (evictions delivered), plus a **carry** if the gates still hold state from
an earlier update upstream of its table. When the gates reopen, a **convergence**
pushes all held state through the rest of the pipeline: it evicts nothing, so it is not
TTE, but it occupies the thread, and an update arriving meanwhile waits. Gates reopen at
the earlier of the first `P_BATCH` (100) cache misses after an eviction or `T_PROP_S`
(2 s) after they closed. Under line-rate traffic the batch fills in well under a
millisecond, so convergence follows every eviction and the timer rarely fires.

```
TTE(update) = wait for thread + carry of upstream held state + gated step
```

### Modelling rules

- **Carry cost is the held pattern's per-table cost over the distance**, not a fixed
  amount added to every downstream update.
- **Each pattern updates its own table** (from the Sable config, echoed in the timing
  logs: P1→T6, P2→T10, P3/P4/P5→T16). Carry is only possible from P1 to P2–P5 or from P2
  to P3–P5.
- **Convergence is not free.** It evicts nothing but occupies the thread for the ungated
  minus gated cost. Ignoring it hides the one real catch-up mechanism.
- **The batch release reopens the gates too**, not only `T_PROP_S`. Under heavy
  slow-path traffic it always wins. `SLOW_PATH_TRAFFIC = False` gives the timer-only
  regime; the summaries report both on identical arrivals.
- **Rounds alternate** insert, delete, insert… per pattern, as in the end-to-end
  methodology, so both measured rounds appear.
- **One wait is bounded, the TTE is not strictly.** A single wait is at most one gated
  step plus one convergence, but two updates queued behind one convergence can carry
  state between them. The summaries count the updates above `T_PROP_S`; write "each wait
  is bounded", not "TTE is bounded".

### Sable (-Gate, -Prop)

`simulate_ungated()` uses the same FIFO thread, with each update costing the ungated TTU
(`sable-naive`): full propagation inside the step, so no convergence, no carry, and the
timer is irrelevant.

### Iterative revalidation

One pass per update, drawn from the measured revalidation passes in the OVS log. **No
coalescing and no queueing.** The OVS log shows back-to-back passes after every update,
and an update landing mid-pass is only evicted by a later pass; modelling either would
make the baseline slower. Keeping the baseline at its best case makes the comparison
conservative; say so in any write-up.

## Where every input comes from

| source | used as |
|---|---|
| `csv/e2e-sable-speedup/e2e-update-time-speedup-OLS.csv` | `revalidation`, `sable` (gated) and `sable-naive` (ungated) TTE per pattern; asserted against the logs below |
| `results/timing-ovn-logical-switch-<pattern>.log` | the table each pattern updates (`Callback table: T6`), the insert and delete TTUs with and without early eviction, and the per-table circuit profiles (`T14: 0.403 seconds`) |
| `results/sable-ovn-logical-switch-<pattern>.log` | a second measured run per pattern (`JITTER_MODE = "measured"`) |
| `data/ovs/ovs-vswitchd-ovn-logical-switch-pruning.log` | the revalidation passes in its last lines |
| `csv/e2e-sable-cache-evictions/e2e-cache-evictions.csv` | entries evicted per pattern → miss rate → batch fill time |
| `data/caida-packet-size-distribution-1M.txt` | mean packet size → packet rate at 100 Gbps, as in `results-e2e` |

**Per-table costs** are differences between profile snapshots (after-insert − base,
after-delete − after-insert). Summed over the tables downstream of the updated one, they
equal ungated − gated TTU to within a millisecond; the notebooks assert this.
`results-bm.ipynb` uses the same construction for the optimizations figure's gated
series with skipped tables (P1 at T14–T18); these notebooks apply it to every pattern at
its own table and over any distance.

The pipeline is OVN logical switch deliberately: it is the deepest pipeline, has the
smallest speedup, and is the only one with the skipped-tables ablation this model
generalizes.

**Per-update costs (`JITTER_MODE = "measured"`).** Each update picks one of the two
logged runs of its pattern and takes that run's gated, convergence and ungated costs for
its round; iterative picks one of the logged revalidation passes. Every plateau and jump
on the ECDF is a logged number; the continuous stretches are waits. The summary prints
how far each pattern's resampled mean sits from the CSV value instead of asserting
equality. `"lognormal"` (mean-one multipliers, σ from the same samples) exists as a knob
but produces smooth sigmoids that hide the measured steps; the main figure uses
`"measured"`.

## The arrival process

A homogeneous Poisson process is the wrong model for bursty updates (constant density,
no lulls). The run is divided into slots, one pattern active per slot, each filled at
that pattern's rate: P1, P2 and P3 at 1/min in 5 s slots, P4 at 100/min and P5 at 20/min
in 10 s slots. Counts are Poisson draws; arrivals within a slot are sorted uniforms.
`draw_schedule()` rejection-samples until no pattern repeats in adjacent slots, every
pattern is present and the horizon is filled exactly. Compressing the rare patterns into
a minute is the stress; call it an "illustrative stress mix".

`draw_arrivals(rng, horizon_s)` is shared by the exemplar and the long-run statistics.
RNG order: the schedule rejection loop, then per slot a Poisson draw and uniforms, then
`rng.choice(...)` over the revalidation passes for iterative. Rounds and tables consume
no randomness.

## Rendering

**TTE pulse train.** The y axis is pseudo-log
(`scales::transform_pseudo_log(sigma = 1, base = 10)`, breaks 0/10/100/1000): TTE spans
milliseconds to over a second and rests at zero, so neither a linear nor a log axis
works. `pulse_train()` sweeps interval boundaries and takes the longest outstanding
eviction; never emit rectangle vertices in sequence (x goes backwards on overlap and
draws diagonals). About 60 s is the longest horizon where 500 ms pulses still read as
rectangles; check renders at 450 dpi or more, since 200 dpi merges distinct pulses.
ggplot2 4 uses `transform =`, not `trans =`.

**Stale packets.** Each update adds its pattern's evictions on arrival and removes them
one TTE later; outstanding updates stack. Stale entries × `packets_per_ms / CACHE_SIZE`
(the `results-e2e` expression) gives the stale packet rate. y is `log10` from a
`Y_FLOOR_PPS` floor of 1e4 (zero between evictions is drawn at the floor; say so in the
caption) to the decade above the peak, with `10^x` tick labels. Slot and convergence
rectangles need finite y bounds on the log axis: `-Inf` becomes NaN under the transform
and silently drops the layer. The notebook asserts that the area under each trace equals
the per-update entry-seconds clipped to the horizon.

**CDF.** ECDF on y (0–1, two-decimal labels), TTE on a log x axis with `10^x` ticks,
`geom_step`, colors `firebrick3`, `blues[2]`, `blues[4]` in the order `revalidation`,
`sable-naive`, `sable`. The `_fit` companion is a Gaussian-kernel CDF in log-TTE
(Silverman bandwidth, `math.erf`; no scipy) drawn as solid curves, with the KS distance
to the ECDF printed. Keep the fit off the main figure.

**Annotations on the time series**, all `show.legend = FALSE` and explained in the
caption:

| layer | data | meaning |
|---|---|---|
| grey `geom_rect` on the baseline, drawn before the lines | `stress_convergence_df` | the thread converging held state |
| blue ▼ (`shape = 25`) at the pulse top | `stress_inflated_df` | TTE inflated by a wait or carry |
| grey ✕ (`shape = 4`) on zero | `stress_tprop_df` | `T_PROP_S` reopened the gates; usually empty under traffic, and a 0-row data frame is fine |

Slot shading uses `Pastel2[1:5]` at alpha 0.55 with text labels; technique colors are
`firebrick3` and `Blues[5:9][4]`; the legend sits above the panel; 7 mm top margin;
5.0 × 2.0 in.

## Seeds

`SEED = 1858` (time series) was chosen by scanning for a trace where both dense patterns
appear twice away from the edges and one P1 or P2 update lands late enough in its slot
that its convergence runs into the following dense burst, which is the mechanism the
figure must show. If the inputs change, rescan. Describe the exemplar as an illustrative
trace, not a random sample. Both time-series notebooks use the same seed so they
describe one run. `bm-tte-cdf` uses `SEED = 2025`.

Quote statistics (percentiles, inflated fraction, updates above `T_PROP_S`) from the
24 h CDF notebook's summary, not from the 60 s exemplar.

## Knobs (parameters cell)

`HORIZON_S`, `SLOT_S_DENSE` / `SLOT_S_SPARSE`, `SPARSE_THRESHOLD`, `T_PROP_S` (2.0),
`P_BATCH` (100), `LINE_RATE_GBPS` (100), `CACHE_SIZE` (100 000), `SLOW_PATH_TRAFFIC`,
`SEED`, `Y_FLOOR_MS`, plus `JITTER_MODE` in `bm-tte-cdf` and `Y_FLOOR_PPS` in
`bm-time-series-stale-pkts`. The 24 h horizon controls the CDF tail's detail;
a run takes a few minutes and writes about 18 MB to `csv/bm-tte-cdf/`.

## Known gaps

- Feeding the re-added flows back into the circuit is not costed; it is unmeasured at
  `P_BATCH` granularity and would add thread occupancy after every eviction.
- `T_PROP_S` is modelled as armed when the gates close and cancelled by a convergence;
  the OVS-side implementation is not in this repo.
- Queued updates are served one step each; a real step would batch them, with the same
  TTE.

## Outputs

- the four PDFs listed above
- `csv/bm-time-series-stress-test/`: per pattern and round inputs (table, gated,
  ungated, convergence, evictions, batch fill), per-table costs, per-update TTE (time,
  pattern, round, table, wait, carry, TTE), pulse train, slots, convergence intervals
- `csv/bm-time-series-stale-pkts/`: the same inputs plus the stale-entry and packet-rate
  step signal and per-update stale packets
- `csv/bm-tte-cdf/`: the same inputs plus the jitter samples, the 24 h per-update TTEs,
  the ECDF points and the fitted curves

See `plot-notebooks` for running and editing notebooks.
