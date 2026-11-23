<h2 id="page-home">Home</h2>

**PF: Performance Factor database for Australian yacht racing.** Imports race results
and certificates from SailSys, TopYacht, BWPS, ORC and AMS, optimises a back-calculated
Performance Factor per boat, and exposes the data via a set of pages reached from the
top navigation:

- **Tasks** — controls data import and processing, including scheduling and PF tuning.
- **Analysis** — empirical handicap conversion network and PF optimisation quality.
- **Clubs** — sailing clubs from which race data has been imported.
- **Boats** — *Browse* the boat list, or *Compare* boats with a back-calculated factor chart.
- **Designs** — *Browse* the design list, or *Compare* designs across shared races.
- **Series** — named race series with date range and race count.
- **Races** — individual race results, with a per-division chart on each row.

See [Project Description](Project-Description) for goals and architecture, and
[Processing Pipeline](Processing-Pipeline) for the end-to-end pipeline.

<h4 id="share">Sharing a view</h4>

The **Share** button at the right of the top navigation copies a link to what you are looking at.
On the Boats, Designs, Clubs, Series and Races pages the link keeps the search or filter, the
sort column and direction, the filter tickboxes, the open row (with its race or series chart
division), the ticked rows, the chart settings and the handicap calculator's allocated handicaps.
On Compare Boats and Compare Designs it keeps the boats or designs compared, their chart controls
and the calculator's handicaps. Other pages share their address as is.

For example: on Boats, sort by PP descending, click the top boat, then Share — the link opens Boats
sorted the same way with that boat's details shown. Opening a link applies its settings once; the
settings are then removed from the address bar, so later changes are not undone by a refresh. Links
that carry allocated handicaps can be long.

<h2 id="page-tasks">Tasks</h2>

Controls data import and processing. Tasks are listed in the order they run during a scheduled
run, which matters: *analysis* requires races to be imported first; *reference-factors* requires
analysis; *pf-optimise* requires reference factors. Any task can also be run individually on
demand. Scheduling is configured by day-of-week and time-of-day, and runs all "in schedule" tasks
sequentially.

<h3 id="table-importers">Task List</h3>

The task list shows all available import and processing tasks. Tasks are run in table order
during a scheduled run, which is significant: later tasks depend on the output of earlier ones.
The full dependency chain is:

*sailsys / orc / ams / topyacht / bwps → analysis → reference-factors → build-indexes →
pf-optimise*

Any task can also be triggered individually. The status column updates in real time during a run.
A "Stop schedule" button appears while a schedule is in progress.

<h3 id="col-importer-task">Tasks › Task</h3>

The task name and run mode: **api** means the task fetches from an external network source (may
be slow or fail if the source is unavailable); **run** means it computes from data already in
the local store (always fast).

<h3 id="col-importer-status">Tasks › Status</h3>

**idle** — the task is not running and is ready to start.
**running** — currently executing; logs appear in the server console.

<h3 id="col-importer-run">Tasks › Run</h3>

Click to run the task immediately, regardless of schedule.

<h3 id="col-importer-last-run">Tasks › Last Run</h3>

Local time at which the task last started; — if it has never run.

<h3 id="col-importer-in-schedule">Tasks › In Schedule</h3>

Tick to include this task in the automatic scheduled run. Tasks not ticked are skipped during
scheduled runs but can still be triggered manually.

<h3 id="col-importer-on-start">Tasks › On Start</h3>

Tick to run this task automatically each time the server starts. Useful for tasks like
*build-indexes* which are fast and keep in-memory state fresh after a restart.

<h3 id="task-sailsys">Task: Import SailSys Races</h3>

Fetches the SailSys events configured on each club (Clubs → Edit → SailSys events). Imports
race metadata, divisions, finishers, elapsed times, and certificates inferred from the handicap
used for scoring (`handicapCreatedFrom`). Supports a local file cache for bulk re-processing
without network calls.

Unknown boats are resolved by fuzzy name matching (Jaro-Winkler similarity) or created as new
records. The SailSys boat API is called on demand for design information.

<h3 id="task-orc-api">Task: Import ORC Certificates (API)</h3>
<a id="task-orc"></a>

Downloads the ORC Australian certificate list from the ORC API (`sas.orc.org`); needs an API key in
`config/orc-api-key` or the `ORC_API_KEY` environment variable. For each new certificate, fetches its
data to extract GPH and converts to TCF via `600/GPH`, and keeps the certificate's age date (the
design year). Detects non-spinnaker (NS),
double-handed (DH), and club variants from the `CertType` and `FamilyName` fields. Creates or
updates Boat, Design, and Certificate records. Idempotent: re-running does not duplicate records.

<h3 id="task-ams">Task: Import AMS Certificates</h3>

Scrapes AMS certificate listings from `raceyachts.org`. Creates Certificate records with
`system="AMS"`. Includes non-spinnaker and two-handed variants.

<h3 id="task-topyacht">Task: Import TopYacht Races</h3>

Scrapes race results from TopYacht club result pages listed in `clubs.yaml`. Parses group
captions to detect handicap system and variant flags — for example, a caption of "Div 1 ORC NS
WL results" sets `system=ORC`, `nonSpinnaker=true`, `windwardLeeward=true`. Multi-page results
(same race, multiple handicap systems) are merged into a single Race record with multiple
divisions. PHS handicap values are excluded; only elapsed times are kept from PHS divisions.

<h3 id="task-bwps">Task: Import BWPS Races</h3>

Imports BlueSail Worldwide Performance System race results from the Cruising Yacht Club of
Australia. IRC-based races providing elapsed times and the AHC used for scoring.

<h3 id="task-analysis">Task: Analyse Certificates</h3>

Builds the **ConversionGraph** — a network of empirical linear fits between handicap systems,
years, and variants. For each boat holding certificates in two different (system, year, variant)
combinations, the pair of TCF values contributes one observation. Observations are grouped by
pair type and a weighted linear regression is fitted. Edges with R² < 0.75 are discarded. The
resulting graph enables conversion between any two connected nodes via shortest weighted path.

<h3 id="task-reference-factors">Task: Calculate Reference Factors</h3>

Traverses the ConversionGraph (DFS) from each boat's certificates toward the target IRC node,
computing an IRC-equivalent Reference Factor. Three variants (spin, nonSpin, twoHanded) are
computed independently. After certificate-based factors are assigned, the task iterates:
design-level aggregation and race co-participation propagation extend coverage to boats without
direct certificates, up to 20 iterations or until no new factors are produced.

<h3 id="task-build-indexes">Task: Build Indexes</h3>

Rebuilds the in-memory navigation indexes: boatId → race IDs, designId → boat IDs, seriesId →
boat IDs. These indexes are volatile (lost on server restart) and must be rebuilt after any
import that adds new boats or races. The task is fast (<1 second) and is typically ticked "on
start".

<h3 id="task-pf-optimise">Task: PF Optimise</h3>

Runs the Alternating Least Squares (ALS) optimisation to produce Performance Factors
for all boats in the database. The optimisation solves jointly for:

- PF per boat — one stable value across all races in scope
- T₀ per race — the estimated reference time for each race

A regularisation term (controlled by λ) pulls each boat's PF toward its Reference Factor,
weighted by RF confidence. The outer loop recomputes entry weights from residuals (outlier
down-weighting) and re-runs the inner ALS until weights stabilise. See
[Processing Pipeline](Processing-Pipeline) steps 13–19 for the full mathematical
description.

<h3 id="task-save-database">Task: Save Database</h3>

Flushes the data store to disk, rewrites `admin.yaml`, and prunes the user requests log.

<h3 id="task-clear-cache-orc">Task: Clear ORC Cache</h3>

Deletes the cached ORC downloads (`cache/orc`), so the next ORC import fetches everything afresh.

<h3 id="task-clear-cache-sailsys">Task: Clear SailSys Cache</h3>

Deletes the cached SailSys responses (`cache/sailsys`) — including cached errors, which otherwise
keep a series from being fetched again.

<h3 id="configuration">Schedule &amp; Configuration</h3>

<h4 id="config-schedule-days">Schedule Days</h4>

Days of the week on which the scheduled run executes. Multiple days can be selected. No days
selected = schedule disabled. Saturday/Sunday night runs (e.g. 03:00 Sunday) are typical for
low-traffic windows after weekend racing.

<h4 id="config-schedule-time">Schedule Time</h4>

Time of day (server local time) at which the scheduled run begins. All "in schedule" tasks run
sequentially from this start time. A full run including network imports and optimisation
typically takes 5–30 minutes depending on dataset size and network speed.

<h4 id="config-target-irc-year">Target IRC Year</h4>

The IRC certificate year used as the target node in the ConversionGraph — all Reference Factors
are expressed as IRC-equivalent TCF for this year. Leave blank to auto-detect from the most
recently issued IRC certificates in the database. Set explicitly when fresh IRC data has not yet
been imported but you want to lock to the current year, or when testing with historical data.

<h3 id="hpf-params">PF Parameters</h3>

These parameters control the ALS optimisation algorithm. Changes take effect on the next run of
the *pf-optimise* task. The PF Run Quality panel on the Analysis page shows whether the current
settings achieve convergence and what fit quality results.

<h4 id="config-pf-lambda">Lambda (Regularisation)</h4>

The regularisation strength λ controls how strongly each boat's PF is pulled toward its
Reference Factor. The per-boat pull is weighted by that boat's RF confidence weight, so
well-certificated boats are anchored more tightly than those relying on propagated factors.

- λ = 0 — pure race-data optimisation; PF values float freely. The race results only fix
  each boat's PF relative to the others (scaling every PF and every par time together fits
  the results equally well), so without λ the solution is unidentified up to a global scale.
  Any λ > 0 fixes that scale: the fleet as a whole sits on the RF (IRC) scale, while each boat
  can still move from its RF as far as its results justify.
- λ = 10 (typical default) — moderate anchor; PF can deviate from RF but is pulled back.
- Higher λ — stronger trust in certificates over race results. Increase if PF values drift far
  from certificates for well-certificated boats.

<h4 id="config-pf-convergence">Convergence Threshold</h4>

Inner loop convergence criterion. The ALS inner loop stops when the maximum change in any
log(PF) across a single iteration falls below this value. Default ~0.0001. Smaller = tighter
solution but more iterations per outer cycle. Increase if inner convergence is very slow;
decrease for maximum precision.

<h4 id="config-pf-max-inner">Max Inner Iterations</h4>

Maximum number of ALS iterations (alternating T₀ solve then PF solve) per outer reweighting
cycle. Increase if the quality report shows "inner loop did not converge". Typical convergence
occurs within 20–50 iterations for well-conditioned problems.

<h4 id="config-pf-max-outer">Max Outer Iterations</h4>

Maximum number of outlier reweighting cycles. Each outer cycle: recomputes entry weights from
current residuals, then re-runs the inner ALS to convergence. Typically 3–5 outer iterations
suffice. Increase if the quality report shows "outer loop did not converge".

<h4 id="config-pf-outlier-k">Outlier K (IQR Multiplier)</h4>

Controls the aggressiveness of outlier down-weighting via a Cauchy weight function. An entry
with residual magnitude greater than k × IQR is treated as an outlier and assigned reduced
weight (but never excluded entirely). Default ~2.0. Lower = more aggressive suppression (useful
for noisy datasets); higher = more permissive (useful when the fleet is homogeneous and outliers
are genuine).

<h4 id="config-pf-asymmetry">Asymmetry Factor</h4>

Extra penalty multiplier applied to entries where the boat finished faster than the model
predicts (negative residuals). Reflects the asymmetry principle: it is essentially impossible
for a boat to genuinely sail faster than its potential in a small fleet; an apparently
outstanding result is more likely to reflect poor performance by the rest of the fleet or a
favourable weather/tide gate.

Default ~1.5 means unexpectedly fast entries are down-weighted 1.5× harder than equivalently
slow entries. Higher values are more conservative about crediting apparently outstanding
performances.

<h4 id="config-pf-outer-damping">Outer Damping Factor</h4>

Blend fraction for weight updates between outer reweighting cycles (0–1). The updated weight is
a blend of the previous weight and the weight recomputed from current residuals:
`new_weight = damping × computed + (1 − damping) × old`. Lower values damp oscillation at the
cost of slower convergence. Default 0.5. Set to 1.0 for no damping (may oscillate on
poorly-conditioned problems).

<h4 id="config-pf-age-half-life">Age Half-life (years)</h4>

Older results count less when fitting a boat's PF and when propagating an RF from races. A
result counts **0.5^(age / half-life)**, where its age is measured back from the **boat's own most
recent race** in that variant — not from today — so a boat that has not raced for some years keeps
its last results at full weight rather than fading to nothing.

With the default of **2 years**, a result 2 years older than the boat's latest counts half, 4 years
older a quarter, and 5 years older about 0.18. The PF is meant for setting a season's initial
handicaps, so it deliberately reflects a boat's established capability rather than its latest
form: after a long break, a boat's first few new results move its PF only gradually (about a
season of new racing to outweigh a full old season). A boat that was materially changed is better
split deliberately (an alias or design override with dates) than chased by a shorter half-life.

Only each boat's own PF update and its PF confidence are decayed — not the division par times
(T₀), since each boat's decay depends on its own latest race. Decay also means fewer *effective*
results per boat, so PFs carry slightly more noise. **0** turns age decay off.

<h4 id="config-pf-cross-variant">Variant Ratio Pull</h4>

Pulls the gap between a boat's spin, non-spin and two-handed PFs toward the gap between its own
RFs in those variants. Only the gap is held, not the level: a boat that sails 3% better than its
certificate keeps that in every variant. It stops a variant with a few unusual results (e.g. a
season of non-spin twilights) drifting away from the boat's other variants. 0 = off. Suggested 2.

<h4 id="config-pf-graph-cross-variant">Fleet Variant Pull</h4>

Pulls each of a boat's variant PFs toward the fleet-wide conversion from its other variants (the
typical spin to non-spin ratio from the conversion graph), whatever the boat's own RFs say. A mild
always-on prior. 0 = off. Default 0.25.

<h4 id="config-pf-variant-order">Variant Order Pull</h4>

One-sided: acts only when a boat's non-spin or two-handed PF comes out **above** its spin PF and
the boat has raced both variants, pulling the pair back toward the boat's RF gap between them (or
together, if it has no RF in one of them). Boats already in order are untouched, so it fixes the
inversions the ratio pull leaves without moving anyone else. No-spinnaker designs are exempt for
spin/non-spin. 0 = off. Suggested 8.

<h4 id="config-pf-outer-convergence">Outer Convergence Threshold</h4>

Outer loop convergence criterion — maximum allowed change in any entry weight between consecutive
outer cycles. Default 0.01. Increase (e.g. to 0.3) if the outer loop consistently fails to
converge within the allowed iterations; this trades precision for tractability. Decrease for
tighter convergence at the cost of more outer cycles.

<h4 id="config-pf-outer-pf-convergence">Outer PF Convergence Threshold</h4>

The outer loop also stops when the largest change in any boat's log PF between cycles is below this.
PFs are the optimiser's actual output, so converging on PF stability is at least as meaningful as
converging on weight stability — in practice, with damping, the weight change rarely falls below its
own threshold and this is what ends the run. Default 0.001; typical range 0.0001–0.05.

<h4 id="config-pf-log-diagnostics">Log Outer Diagnostics</h4>

When enabled, each outer cycle logs the five results whose weights changed most and the five boats
whose PFs moved most — useful for diagnosing a run that keeps cycling without settling. Off by
default; turn it on for one run and off again.

<h4 id="config-pf-dubious-factor">Dubious Factor</h4>

A boat whose PF is above this begins a linear ramp of its results' weights towards zero, so very
fast boats (which sit at the tail of the handicap range and distort the analysis) count for less.
Default 1.5.

<h4 id="config-pf-max-factor">Max Factor</h4>

A boat whose PF is at or above this gets zero weight on its results, excluding it from the analysis
entirely. Must be greater than the Dubious Factor; between the two, weights ramp linearly. Default 2.0.

<h2 id="page-analysis">Analysis</h2>

Visualises the empirical conversion network between handicap systems (IRC, ORC, AMS) across years
and variants. Each edge represents a linear regression computed from boats holding certificates
in both systems. Click an edge to see the scatter plot and a conversion lookup table. The PF
Run Quality panel appears here after the optimiser has run.

<h3 id="chart-network">Handicap Conversion Network</h3>

A graph visualising the empirical linear relationships between handicap systems (IRC, ORC, AMS)
across years and variants. Each **node** represents one (system, year, variant) combination —
for example "IRC spin 2024" or "ORC NS 2023". Each **edge** is a linear fit computed from boats
that hold certificates in both endpoint systems.

Edge colour intensity reflects R² — darker edges have stronger fits with more predictive power.
Hover over an edge to see the R², sample count, and conversion slope. Click an edge to load the
scatter plot and conversion table for that pair.

The network is built by the *analysis* task. A minimum R² of 0.75 is required for an edge to be
included. Year-to-year edges within the same system capture IRC certificate reissue inflation
across seasons.

<h3 id="chart-analysis">Analysis Scatter Plot</h3>

Scatter plot of paired handicap observations for the conversion selected in the dropdown (e.g.
"IRC spin 2024 → ORC spin 2024"). Each point is one boat with certificates in both systems. The
regression line shows the best-fit linear conversion; points beyond 2.5σ are excluded from the
fit (but still plotted). The optional "Error band" checkbox shows a ±1σ envelope around the
regression line.

A tight cluster near the regression line indicates a reliable conversion — these two systems
track each other closely. A wide scatter indicates poor inter-system agreement and the resulting
edge will have lower weight in the ConversionGraph.

<h3 id="table-conversion">Conversion Table</h3>

A lookup table applying the fitted linear conversion over a configurable range of input values.
Set the Min, Max, and Step values, then click Update to regenerate. Useful for manually
converting a known handicap from one system to another, or for sanity-checking that the fitted
conversion is sensible at the extremes.

<h4 id="col-conv-x">Conversion Table › x</h4>

Input value in the source handicap system (e.g. IRC TCF). Varies from Min to Max in steps of Step.

<h4 id="col-conv-y">Conversion Table › Predicted y</h4>

Predicted output value in the target handicap system via the fitted linear conversion
`y = a·x + b`.

<h4 id="col-conv-weight">Conversion Table › Weight</h4>

A proportional bar showing the effective density of training observations near this x value.
Values near the centre of the training range have high weight; values at the extremes
(extrapolations) have lower weight and should be treated with more caution.

<h3 id="pf-quality">PF Run Quality</h3>

Summary statistics from the most recent PF optimisation run, displayed on the Analysis page.
These help assess whether the current configuration is appropriate and whether the results can
be trusted. All statistics are from the last completed run of *pf-optimise*.

<h4 id="pf-quality-convergence">Convergence</h4>

Whether both the inner ALS loop and the outer reweighting loop converged within their allowed
iteration limits. Non-convergence means the solution may be suboptimal:

- **Inner did not converge** — increase Max Inner Iterations or relax Convergence Threshold.
- **Outer did not converge** — increase Max Outer Iterations, raise Outer Convergence Threshold,
  or reduce Outer Damping Factor to damp oscillations.

<h4 id="pf-quality-scale">Scale</h4>

The number of boats, race divisions, and individual race entries used in the optimisation.
Larger numbers generally mean more reliable results. If the counts are much lower than expected,
check that *build-indexes* has run after the most recent import.

<h4 id="pf-quality-fit">Fit Quality</h4>

Median absolute residual and spread (IQR of residuals) across all race entries. Residuals are
in log space; a median absolute residual of 0.02 means the typical entry's elapsed time differs
from the model by about 2%. Lower values indicate a better fit. High spread suggests either
highly variable race conditions or a dataset with many outlier races.

<h4 id="pf-quality-outliers">Outliers</h4>

The number of entries assigned reduced weight due to large residuals, and the number of race
divisions with high internal spread (IQR/T₀ above threshold). These are down-weighted rather
than excluded, so they still contribute to the optimisation but with less influence. A high
outlier count may indicate noisy source data or an Outlier K setting that is too permissive.

<h4 id="pf-quality-confidence">Confidence</h4>

Median boat confidence score across all boats in the optimisation, reflecting the quantity and
quality of race data per boat. A score near 1.0 means most boats have well-supported PF
estimates; a low median score means many boats have few races or highly variable results.
Individual boat confidence scores are shown in the PF Detail table.

<h2 id="table-clubs">Clubs</h2>

Sailing clubs from which data has been imported. The club ID is the club's website domain, chosen
because it is stable and unique. Click the race count to filter the Races tab to that club's races.

<h4 id="col-club-id">Clubs › ID</h4>

Website domain (e.g. `myc.com.au`, `cyca.com.au`). Used as the stable identifier and as the
prefix in race IDs.

<h4 id="col-club-short">Clubs › Short Name</h4>

Abbreviation used in result headers and source data (e.g. MYC, CYCA, RBYC).

<h4 id="col-club-name">Clubs › Full Name</h4>

The club's full official name.

<h4 id="col-club-state">Clubs › State</h4>

Australian state or territory: NSW, VIC, QLD, WA, SA, ACT, TAS, or NT.

<h4 id="col-club-boats">Clubs › Boats</h4>

Number of boats in the database whose home club is this club. Click to filter the Boats tab to
show only those boats.

<h4 id="col-club-series">Clubs › Series</h4>

Number of series run by this club. Click to show them in the Series table.

<h4 id="col-club-races">Clubs › Races</h4>

Total races imported from this club. Click to filter the Races tab.

<h4 id="col-club-excl">Clubs › Excluded</h4>

Excluded clubs are hidden from analysis. Individual races from an excluded club can still be
included if explicitly unexcluded.

<h2 id="table-boats">Boats</h2>

The Boats top-level page has two modes selected from the nav dropdown: **Browse** lists all boats
with sortable columns and a detail drawer per row; **Compare** plots back-calculated factor over
time for one or more selected boats and offers a multi-boat handicap calculator.

<h3 id="boats-browse">Browse</h3>

Lists all boats in the database. Boats are identified by sail number and name; because neither
is guaranteed unique, two source records for the same physical boat may appear as separate rows.
Use the merge function (checkboxes → merge) to consolidate them.

The **RF** and **PF** columns are colour-coded: green indicates high confidence (weight close
to 1.0), red indicates low confidence. A dash (—) means no value has been computed for this
variant.

<h4 id="col-boat-id">Boats › ID</h4>

A unique stable identifier constructed from the normalised sail number, boat name, and design ID.
The format is `sailnum-name-designid` (e.g. `AUS1234-raging-tp52`). IDs are never derived from
SailSys or TopYacht internal IDs, which are stored only in alias tables for ingestion purposes.

<h4 id="col-boat-sail">Boats › Sail Number</h4>

The sail number as recorded in the primary source. Country prefixes (e.g. AUS, GBR) are preserved.
Sail numbers are not unique — different boats may share the same number, and the same boat may
have its number recorded differently across sources.

<h4 id="col-boat-name">Boats › Name</h4>

Boat name from the primary source. Aliases and name variations are reconciled during import using
configurable fuzzy-matching; the canonical name shown here is whichever was first recorded or
promoted by an admin merge.

<h4 id="col-boat-design">Boats › Design</h4>

The design (class) ID linking this boat to a Design record. Derived from the ORC `Class` field
where available, or from the SailSys `make`/`model` fields otherwise. Click to see the associated
design record in the Designs tab.

<h4 id="col-boat-rf">Boats › Reference Factor (RF)</h4>

The IRC-equivalent handicap derived from this boat's measurement certificates (IRC, ORC, AMS)
via the conversion network. Three variants are computed independently: spinnaker (spin),
non-spinnaker (NS), and two-handed. The value shown in the table is the spin variant; the full
breakdown is in the boat detail panel.

Weight reflects confidence: 1.0 = derived directly from a certificate in the target year; lower
= inferred via multi-hop conversion, design-level aggregation, or race co-participation propagation.
See the colour scale: green = weight close to 1.0, red = low weight.

<h4 id="col-boat-pf">Boats › PF</h4>

The Performance Factor — the back-calculated handicap from the ALS optimisation
averaged over all recorded race entries for this boat. The weight reflects the quantity and
quality of contributing races; a boat with few races or highly variable results will have low
PF weight. Colour scale matches RF.

<h4 id="col-boat-profile">Boats › Overall (Performance Profile Score)</h4>

The normalised area of the performance profile hexagon — a single number in [0, 1] summarising
how the boat compares to the active fleet across six dimensions over the last 24 months. A
score of 1.0 would mean the boat ranks first in the fleet on every spoke simultaneously; 0.0
means last on every spoke. In practice most boats sit between 0.1 and 0.5. Click the boat row
to see the full hexagon chart and per-spoke details. See [Performance Profile](#chart-profile)
for spoke definitions.

Only boats with at least 3 distinct races in the last 24 months receive a profile score. Boats
with fewer races are excluded from the ranking pool entirely, so the score reflects only the
regularly active fleet.

<h4 id="col-boat-club">Boats › Club</h4>

The home club identifier (website domain). A boat may be associated with multiple clubs across
different source systems; the value shown is the primary club from the most authoritative source.

<h4 id="col-boat-finishes">Boats › Finishes</h4>

Total race finishes recorded in the database across all clubs and series. Click the number to
switch to the Races tab filtered to show only races for this boat.

<h4 id="col-boat-excl">Boats › Excluded</h4>

Tick to exclude this boat from all analysis, charts, and PF calculations. Use for test entries,
ghost boats, or data errors. Excluded boats are still visible in the data browser (greyed out)
unless "Show excluded" is unticked.

<h4 id="table-ref-factors">Reference Factors Table</h4>

Click any boat row to expand the detail panel. Below the JSON record, two tables are shown:
Reference Factors and PF Detail.

The Reference Factors table shows the IRC-equivalent Reference Factor for each handicap variant
(Spin, Non-Spin, Two-Handed), alongside the confidence weight and the generation (number of
propagation hops from a direct certificate). These are the anchor values fed into the PF
optimiser.

<h4 id="col-ref-variant">Reference Factors › Variant</h4>

Spin (with spinnaker), Non-Spin, or Two-Handed. Each variant is computed independently because
ORC, AMS, and IRC all issue separate certificates for different sailing configurations.

<h4 id="col-ref-value">Reference Factors › Value</h4>

IRC-equivalent TCF (Time Correction Factor) for this variant, converted to the target IRC year
via the empirical conversion network. A value of 1.000 represents the hypothetical reference boat.

<h4 id="col-ref-weight">Reference Factors › Weight</h4>

Confidence weight for this factor, between 0 and 1. The weight starts at 1.0 for a direct
certificate in the target year and degrades through each source of uncertainty:

| Source | Weight |
| --- | --- |
| Direct certificate, target year | 1.00 (base) |
| ORC club certificate | × 0.90 |
| Windward/leeward cert (ORC WL) | × 0.80 |
| Design-level aggregate (step 12) | × 0.85 (max) |
| Race co-participation propagation | × 0.70 (max) |
| Design combination (step 13) | natural blend — high agreement → higher combined weight |
| Each year from target (certificate age) | × 0.80 per year |
| Each ConversionGraph hop | × edge weight (R²-derived) |

The weight is treated as inversely proportional to variance in log space. See
[Error Bars](Error-Bars) for the full derivation.

<h4 id="col-rf-gen">PF Detail › Gen</h4>

Generation: how many propagation or combination steps removed from a direct certificate.
Generation 0 = direct certificate (or one-hop graph conversion from a direct certificate).
Generation 1+ = race co-participation propagation, design combination, or cross-variant
derivation; each step increments the generation by 1. Higher generations carry more uncertainty
and lower weights.

<h4 id="table-pf-detail">PF Detail Table</h4>

Shows the optimised Performance Factor for each variant alongside the corresponding
Reference Factor, for easy comparison. The columns mirror the PF summary on the Boat Comparison
page.

<h4 id="col-pf-variant">PF Detail › Variant</h4>

Spin, Non-Spin, or Two-Handed — matching the RF variant. PF is computed separately for each
variant using only races run under that handicap configuration.

<h4 id="col-pf-rf">PF Detail › RF</h4>

The Reference Factor for this variant — the certificate-derived anchor value. See
[Reference Factors › Value](#col-ref-value).

<h4 id="col-pf-value">PF Detail › PF</h4>

The Performance Factor — the back-calculated handicap from the ALS optimisation. A
value close to RF means the boat's race history is consistent with its measurement certificate.
A persistent gap may indicate the certificate is stale, the boat has been modified, or the fleet
it races against has systematically drifted.

<h4 id="col-pf-weight">PF Detail › PF Weight</h4>

Confidence weight for the PF estimate, derived from the number and quality of contributing race
entries. More races and more consistent results yield higher weight.

<h4 id="col-pf-delta">PF Detail › Delta</h4>

PF minus RF in the same units. Near zero = race history is consistent with the certificate.
Positive delta = the boat races faster than its certificate predicts (PF > RF). Negative delta
= it races slower (PF < RF). Large deltas on high-weight boats are worth investigating.

<h4 id="col-pf-races">PF Detail › Races</h4>

Number of race division entries contributing to this PF estimate. More races generally means
higher confidence, but consistency across races matters more than sheer count.

<h4 id="chart-profile">Performance Profile</h4>

A hexagon radar chart showing how this boat compares to the active fleet across six
fleet-relative percentile scores, each computed from the last 24 months of race data. Each spoke
ranges from 0 (worst in fleet) to 1 (best in fleet), where rank is relative to all boats with at
least 3 distinct recent races. The overall score shown below the chart is the normalised polygon
area of the hexagon (see [Boats › Overall](#col-boat-profile)).

The six spokes, in hexagon order (Frequency, Diversity, Consistency, NonChaotic, Stability, Results;
adjacent spokes reinforce each other in the area — see
[Performance Profile](Performance-Profile#spoke-order)):

| Spoke | What it measures | How it is scored |
| --- | --- | --- |
| **Frequency** | How much time the boat spends racing, and how broadly across the year | Percentile rank of a duration-weighted race count multiplied by a small year-spread bonus. Each distinct race contributes *(race duration / fleet-median duration)<sup>α</sup>*, where α ≈ 0.26 (a race twice as long counts 1.2× more). The total is then multiplied by *0.85 + 0.15 × min(months_active, 24) / 24*, so a boat racing in 1 month gets ≈ 0.86 and a boat racing in every month of the window gets 1.0. The bonus is deliberately small so duration-weighted race count remains the dominant contribution. Minimum 3 distinct races required to appear in the fleet ranking at all. |
| **Diversity** | How broadly and how often the boat races against varied opposition | Percentile rank of a variant-weighted Σ(√encounters) score. For each distinct (opponent, variant) pair encountered in recent races, the contribution is *variant_weight × √(encounters)*, with variant weights Non-spin = 0.8, Spin = 1.0, Two-handed = 1.2 (configurable). The square root damps repeats so distinct opposition still dominates, but a boat that *frequently* races a diverse field scores higher than one with the same breadth of opposition met only once or twice. The same opponent met in two different variants counts as two pairs. |
| **Consistency** | How tightly the residuals cluster around zero (with extra weight on fast surprises) | Percentile rank of the asymmetrically weighted mean squared residual across recent race entries (lower = better). Every race counts equally regardless of outlier status, so a boat with large residuals is correctly penalised even if those races were down-weighted in the PF optimiser.<br><br>*Asymmetric weighting:* negative residuals (boat *faster* than its PF predicted) are weighted 1.5× more than positive residuals (slower) of the same magnitude. A fast surprise suggests untapped potential and a genuinely inconsistent boat, whereas slow days are more often explained by gear, tactics or a single bad start.<br><br>*Discards:* similar to series scoring, a configurable number of most-divergent results are excluded before computing the mean. One additional result is dropped for every N distinct races sailed (default N = 11), so a boat with 11 recent races gets 1 discard, 22 races gets 2, and so on. This rewards boats with a long track record by forgiving occasional bad days. |
| **NonChaotic** | Whether a boat's errors come in disorderly races (the rest of the fleet also strayed from its handicaps — excusable) or orderly ones (the rest of the fleet finished close to its handicaps — its own) — the pattern of its errors, independent of their size | Percentile rank of the orderly-race share of error: the boat's mean squared residual with each race weighted by 1 / (spread of the *other* boats in its division), divided by its plain mean squared residual (lower = better), shrunk towards the fleet median for small samples. Independent of Consistency, so a consistent boat's one blunder in an orderly race counts heavily. Boats with fewer than 5 races in divisions of 4+ boats score 0. See [Performance Profile](Performance-Profile#4-nonchaotic). |
| **Stability** | Whether the boat's trend is level or declining | Percentile rank of an asymmetric slope penalty from a weighted linear regression of residuals against race date. A level trend (slope ≈ 0) incurs no penalty and ranks best. An improving trend (negative slope — boat getting faster relative to the fleet) incurs half the penalty of an equivalent declining trend. A declining trend (positive slope — boat getting slower) is penalised most heavily, since it suggests the current PF may already be stale. |
| **Results** | How well the boat places once every boat's time is corrected by its PF | Percentile rank of the boat's mean finishing percentile on PF-corrected time in its divisions (1 = first, 0 = last, ties shared). A mean, so independent of how often the boat races. Divisions with fewer than 3 boats with a PF are left out; a boat with none scores 0. See [Performance Profile](Performance-Profile#6-results). |

The polygon area formula normalises the area so that a perfect hexagon (all spokes = 1) gives
an overall score of 1.0 and a degenerate case (any spoke = 0) collapses the adjacent triangles,
reducing the score.

<h4 id="chart-residuals">Per-Race Residuals Chart</h4>

Scatter plot of per-race residuals in log space over time. The residual for one race entry is:

`residual = log(elapsed × PF) − log(T₀)`

A positive value means the boat finished slower than the fitted model predicted; negative means
faster. Points near zero indicate races where the boat performed close to its PF. Colour
intensity reflects the entry weight used in the optimiser — faint points are outliers that were
down-weighted and contribute little to the PF estimate. A systematic trend (residuals growing
more positive over time) may indicate the boat is slowing relative to the fleet.

<h3 id="boats-compare">Compare</h3>

Select one or more boats and plot their back-calculated per-race factors over time on a single
chart. Useful for comparing how two or more boats have performed relative to each other historically,
or for checking whether a boat's factor is trending.

A handicap calculator is provided that uses the RF and PF for all the compared boats to scale a
handicap allocated to one boat to the others.

<h4 id="chart-comparison">Back-Calculated Factor Comparison Chart</h4>

Scatter plot showing the back-calculated factor for each selected boat over time. Each point is
one race result — the handicap that boat would have needed to be equal-corrected-time with a
1.000 reference boat in that specific race. Hover over a point for race details (date, club,
division, elapsed time).

The **Trend** selector adds one trend line per boat to help identify patterns:

- **None** — no trend line.
- **Linear** — a weighted regression line per boat, showing systematic drift over the full
  history.
- **Average** — a trailing N-finish average, showing recent form relative to longer history.
  Each finish counts by its weight, so a result the optimiser has down-weighted as an outlier
  (a faint dot, or ×) barely moves the line. With **best k of N**, the N − k lowest factors (the
  worst races) in each window are left out. The line starts from the boat's PF (RF for designs),
  as if the boat had N finishes at that level before its first one.

Both trend lines follow the chart's divisor when a PF, RF or allocated-set column is ticked in the
handicap calculator. Hover over a trend line to highlight that boat's points.

**Optimise** — available when an allocated-set column is ticked as the divisor and at least two
boats have a trend line. Each boat's line level is its average over the period shown (the
midpoint of the linear trend, or the mean of the average). Dividing by the allocated handicaps
makes each level scale as 1/handicap, so the button adjusts that set — by the smallest relative
change to the handicaps — until every boat's line has the same level, then redraws. The note
beside the button says how many handicaps changed and by how much at most. A linear trend can
only be scaled, not tilted, so lines with different slopes will still cross. There is no undo
other than **Clear all** or reloading your handicap file, so download the set first if you want
to keep it.

The Variant selector controls which handicap configuration's data is shown. The "All available"
checkbox toggles whether the boat selector shows all boats or only boats that have raced with
every boat currently in the comparison.

<h4 id="table-hpf-calc">Handicap Calculator</h4>

Enter a handicap for one boat or design; the others are automatically scaled by PF (or RF) ratio.
On the Boat Comparison page, the suggested handicap for boat B given a known handicap for boat A
is:

`handicap_B = handicap_A × PF_B / PF_A`

On the Design Comparison page, two suggestions are shown:

- **By RF ratio** — scales by the ratio of design-level Reference Factors. More reliable when
  both designs have strong certificate coverage.
- **By best fit** — applies the direct linear fit from the scatter plot. More accurate when the
  designs race very differently from IRC expectations, or when the RF ratio is poorly calibrated.

Each allocated-handicap column has **−** / **+** buttons that scale all its handicaps by 1%,
keeping the ratios between them. With two or more columns, **Equalise** scales each column the
same way so its average equals the ticked column's (the first column's, if none is ticked) —
averaged over the boats shown that have a value in both — so sets from different sources can be
compared on the same level.

<h4 id="calc-load-file">Loading Handicaps from a File</h4>

**Load handicaps from file** fills the calculator's input column from a JSON file. The file is a
JSON **array** of objects, one per boat (or design). Each object needs at least one way to
identify the boat, and usually a `handicap`:

| Field      | Required  | Meaning                                                                                                                                                 |
|------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `handicap` | optional  | The allocated handicap as a TCF (time-correction factor), roughly `0.1`–`2.0`. A row without one (or `null`) still matches its boat but applies no value. |
| `boatId`   | preferred | The canonical boat id. Files exported from this app carry it, so they reload exactly.                                                                   |
| `sailno`   | —         | Sail number (e.g. `"AUS1234"`); prefixes and leading zeros are normalised on match.                                                                     |
| `name`     | —         | Boat name.                                                                                                                                              |
| `division` | optional  | Division/class name; used only to break ties between same-sail-number boats.                                                                            |
| `variant`  | optional  | `"spin"`, `"nonSpin"`, or `"twoHanded"`. See [On Import](#calc-import-mode).                                                                            |

Rows are matched to the boats in the table in this order of confidence, each boat used at most
once: `boatId` → `sailno` + `name` → `sailno` + `division` → `sailno` alone → `name` alone.

Files produced by **Download handicaps as JSON** contain
`{boatId, sailno, name, handicap, variant}` for each entered boat and round-trip cleanly. A
minimal hand-written file only needs a handicap plus a sail number or name:

```json
[
  {
    "boatId": "aus1234-x7",
    "sailno": "AUS1234",
    "name": "Windfall",
    "handicap": 1.083,
    "variant": "spin"
  },
  {
    "sailno": "SM77",
    "name": "Blue Streak",
    "handicap": 0.975
  },
  {
    "name": "Second Wind",
    "handicap": 1.012,
    "variant": "nonSpin"
  }
]
```

**Loading boats, not just handicaps (Compare Boats only).** If the Compare Boats table is empty
when you load a file, its boats are added to the comparison, then any handicaps are applied. A row
with a `boatId` adds that boat; a row with only a `sailno` and/or `name` is looked up — sail number
and name, then sail number alone, then name alone, each of which must match exactly one boat. Rows
that match no boat (or more than one) are listed as "not found" in the status line. So a file
without handicaps is a quick way to load a set of boats. Once the table has boats, a file only
matches into them, as on the race and series pages, which never add boats from a file.

`variant` accepts the usual spellings — `nonspin`, `NS`, `Non-Spinnaker`, `2H`, `double handed`
and so on — as well as `spin`, `nonSpin` and `twoHanded`.

```json
[
  { "boatId": "aus1234-x7" },
  { "boatId": "sm77-bluestreak" }
]
```

After a load, the status line reports how many entries were read, how many boats matched, and how
many handicaps were applied — so a file whose boats aren't in the current table, or that carries no
handicap values, is easy to spot.

<h4 id="calc-import-mode">On Import (variant handling)</h4>

Controls what happens when a loaded row's `variant` (Spin / Non-Spin / Two-Handed) **differs**
from the variant currently selected for that boat in the table. It has no effect on rows that
carry no variant, or whose variant already matches.

- **Ignore variant** — apply the handicap regardless; leave the boat's current variant unchanged.
- **Set selectors** — switch the boat to the file's variant, then apply the handicap (so PF/RF are
  taken against that variant).
- **Filter by selector** — skip the row: don't apply a handicap whose variant disagrees with the
  boat's current variant. Useful for loading, say, only the spinnaker handicaps from a mixed file.

<h4 id="calc-source-variant">Source Variant</h4>

Lets you override the variant of **every** loaded row before the [On Import](#calc-import-mode)
rule is applied.

- **Auto-detect** — use each row's own `variant` field (or none).
- **Spin / Non-Spin / Two-Handed** — stamp that variant onto all loaded rows, ignoring what the
  file says. Handy for a hand-written file that lists handicaps without labelling them — e.g. force
  "Non-Spin" so the handicaps are matched against each boat's non-spinnaker PF/RF.

<h2 id="table-designs">Designs</h2>

The Designs top-level page has two modes selected from the nav dropdown: **Browse** lists all
designs with their design-level reference factor; **Compare** scatter-plots two design classes
against each other across shared race divisions.

<h3 id="designs-browse">Browse</h3>

Groups boats by design class. The design-level RF is a weighted aggregate of individual boat RFs,
with a 0.85 design-level discount applied to reflect the additional uncertainty of inferring
performance from class-level rather than individual boat certificates. Design-level factors are
used as fallback anchors for boats in the same class that lack individual certificates.

<h4 id="col-design-id">Designs › ID</h4>

Normalised design name used as the primary key (e.g. `j24`, `farr40`). Derived from the ORC
`Class` field where available. Normalisation strips spaces, punctuation, and case differences.

<h4 id="col-design-name">Designs › Canonical Name</h4>

The design name used in all reports and charts — typically the ORC class name or the most common
name found across source systems.

<h4 id="col-design-rf">Designs › Reference Factor (RF)</h4>

Design-level IRC-equivalent RF aggregated across all certificated boats of this class. See
[Boats › RF](#col-boat-rf) for weight interpretation. A design RF is only as reliable as the
certificate data available for boats of this class.

<h4 id="col-design-rf-spin">Designs › RF Spin / RF No-Spin / RF 2-Handed</h4>
<a id="col-design-rf-nospin"></a><a id="col-design-rf-2handed"></a>

The design RF for each variant, on the target-year IRC scale. Colour shows confidence: green high,
red low. — means no boat of the design has a factor for that variant.

<h4 id="ignored-design">Designs › Ignored</h4>

The design is a nonsense one (e.g. "yacht" or "d1") and is treated as if there was no design.

<h4 id="custom-design">Designs › Custom</h4>

The design includes a "custom" or "modified" in the name, so no attempt is made to assign a
design RF.

<h4 id="col-design-year">Designs › Year</h4>

The design year — the year the design first came out. It is the year set on the design edit form,
or else the median ORC certificate age date of the design's boats (for a production design this is
usually the series year, so most boats agree). Hover over the year to see which. Blank when the
design has neither. Used by the design profile's Modern spoke.

<h4 id="col-design-profile">Designs › DP (Design Profile Score)</h4>

The normalised area of the design profile hexagon — a single number in [0, 1] summarising how well
established and well measured the design is in the results, compared with the other designs, over
the last 24 months. Only designs with at least 3 active boats (each with 3 or more races in the last
24 months; boats ticked modified count too) get a design profile. Click the design row to see
the chart; hover over a design elsewhere (the Design column on the boats page, the design
comparison page, the calculator in design mode) for a popup. See
[Design Profile](#chart-design-profile) for the spokes.

<h4 id="chart-design-profile">Design Profile</h4>

A hexagon radar chart of six percentile scores, ranked among designs with at least 3 active boats.
In hexagon order (adjacent spokes reinforce each other in the area: many boats count for more
spread over many clubs, good placings count for more over many races, and a modern design counts
for more with many boats):

| Spoke | What it measures |
| --- | --- |
| **Quantity** | Active boats of the design. |
| **Ubiquity** | The effective number of clubs: 1 / Σ (share of the boats at each club)². Ten boats at one club scores 1; ten boats spread evenly over five clubs scores 5. Unlike clubs ÷ boats, a single boat is not rewarded. |
| **Frequency** | Races per active boat. |
| **Results** | The boats' average finishing place on PF-corrected time (each boat's mean placing percentile, as for a boat's [Results](#chart-profile) spoke, averaged over the design's active boats). Each boat's PF is fitted to its own results, so designs cluster near 0.5; a design scores well when its boats usually sail at or ahead of their PFs. |
| **Consistency** | How little the boats' PFs differ from the design RF: the root mean square of log(PF / design RF), each boat in the variant it raced most (lower = better). Measured against the design RF, not each boat's own: a boat without a certificate gets its RF from its own results, so its PF matches its RF by construction. Boats ticked modified count too, so a class with many boats modified far from its rating scores lower. |
| **Modern** | The design year: newer scores higher, so all else being equal a newer design ranks above an older one. The year is the one set on the design edit form, or else the median ORC certificate age date of the design's boats (each boat's latest ORC certificate; for a production design this is usually the series year, so most boats agree). A design with no year scores 0.5. |

The score below the chart is the normalised polygon area, and the count of active boats.

<h4 id="col-design-boats">Designs › Boats</h4>

Number of boats of this design in the database. Click to filter the Boats tab to show only boats
of this class.

<h4 id="col-design-excl">Designs › Excluded</h4>

Excluded designs are hidden from analysis and charts. All boats of an excluded design are
effectively excluded as well, unless individually overridden.

<h3 id="designs-compare">Compare</h3>

Select two design classes and compare their corrected elapsed times across shared race divisions.
Each shared division provides a direct A-vs-B comparison under identical conditions. A best-fit
line close to the RF-ratio reference line indicates good agreement between the theoretical
conversion (from certificates) and the empirical result.

A handicap calculator (see [Handicap Calculator](#table-hpf-calc)) provides both RF-ratio and
best-fit-based handicap conversion from one design to the other.

<h4 id="chart-design-comparison">Design Comparison Chart</h4>

Scatter plot comparing the corrected elapsed times of two design classes across shared race
divisions — divisions where at least one boat from each class competed on the same day and
course. Blue = Design A, amber = Design B.

The x-axis is the boat's PF (or RF if PF is not yet available); the y-axis is corrected
elapsed time in minutes. Two reference lines are shown:

- **Best-fit line** — linear regression through the scatter.
- **RF projection** — the expected relationship if both designs' corrected times matched their
  reference factors exactly.

A good comparison for handicap cross-referencing shows two tight clusters that overlap in the
corrected-time dimension, with a best-fit line close to the RF projection. Divergence may
indicate one design systematically out- or under-performs its certificate in the conditions
typical of the shared races.

<h2 id="table-series">Series</h2>

Individual race series imported from SailSys, TopYacht, and BWPS. A single series may have
multiple races.

<h4 id="col-series-club">Series › Club</h4>

The club that ran the series. Click to filter the Series table by this club.

<h4 id="col-series-name">Series › Name</h4>

The series name, as given by the source.

<h4 id="col-series-type">Series › Type</h4>

**Spin**, **NS**, **2H**, **Mixed** or **unknown**. The type overrides each entry's own variant:

- **NS** — every entry is non-spinnaker.
- **Spin** — every entry is spin, except two-handed divisions (which stay 2H).
- **2H** — spin entries become 2H; NS entries stay NS.
- **Mixed / unknown** — each entry keeps its own flag.

Boats of a no-spinnaker design are always NS, whatever the series type. *Italic* means the type was guessed from the
series name rather than set (Edit the series to set it). When filtering for Unknown, the bracket
shows what the entries actually are.

<h4 id="col-series-first">Series › First / Last</h4>
<a id="col-series-last"></a>

Dates of the first and last races in the series.

<h4 id="col-series-races">Series › Races</h4>

Number of races in the series. Click to show them in the Races table.

<h4 id="series-chart-trend">Series Chart › Linear trend and Optimise</h4>

**Linear trend** adds a least-squares trend line for every race line shown, fading the race lines
so the trends stand out. A line under the chart title gives each dataset's **weighted average
trend slope** — each race weighted by its number of boats. A slope near 0 means corrected time
does not drift with boat speed: the handicaps treat fast and slow boats alike.

**Optimise** — available when an allocated-set column is ticked (and the x-axis is not the
allocated handicap itself). The weighted average slope is a linear function of the handicaps, so
the button adjusts that set, by the smallest relative change to the handicaps, until it is 0, then
redraws. Only boats in the races and divisions shown are changed. As with **Optimise** on Compare Boats, there
is no undo other than **Clear all** or reloading your handicap file.

<h2 id="table-races">Races</h2>

Individual race results imported from SailSys, TopYacht, and BWPS. A single race may have
multiple divisions (different handicap systems or fleet splits for the same start). Click a race
row to see the full JSON record and the division chart.

<h4 id="col-race-id">Races › ID</h4>

Unique race identifier: `clubDomain–date–nnnn` (e.g. `myc.com.au-2024-11-06-0001`). The
four-digit suffix distinguishes multiple races at the same club on the same date. IDs are never
reused and are independent of source system internal IDs.

<h4 id="col-race-club">Races › Club</h4>

The club that ran this race. Click to filter the Races tab by this club.

<h4 id="col-race-date">Races › Date</h4>

Race date in ISO format (YYYY-MM-DD).

<h4 id="col-race-series">Races › Series</h4>

The series this race belongs to (e.g. Wednesday Night Racing, Autumn Series). Click to filter the
Races tab to all races in this series — useful for browsing a season's results or navigating
prev/next within a series.

<h4 id="col-race-name">Races › Race Name</h4>

The race name or number within its series as recorded in the source system (e.g. "Race 3",
"November 6").

<h4 id="col-race-finishers">Races › Finishers</h4>

Total finishers across all divisions in this race.

<h4 id="col-race-excl">Races › Excluded</h4>

Excluded races are not used in PF calculations. Individual races can be excluded where results
are known to be unreliable (e.g. abandoned race, severe weather split affecting only part of the
fleet).

<h4 id="race-duplicates">Races › Same race imported more than once</h4>

The same physical race is often imported several times: scored in two series (club
championship and pointscore, a female-helm subset of a twilight), under two clubs (a combined
clubs series), or from both SailSys and TopYacht. Two races on the same day are treated as
copies when they share at least two boats and at least 90% of those have identical elapsed
times, to the second.

Each boat's result then counts **once**: in the copy where its division has the most finishers.
In the other copies it is *reference-only* — it still helps set that division's reference time,
so a boat that is only in the smaller copy is measured against the boats it raced, but it does not
count again in the boat's PF, confidence, race count, performance profile or comparison charts.
The race chart shows "Same race as …" with links to the other copies.

If the copies disagree on a boat's variant (spin / non-spinnaker / two-handed):

- a variant set by the race — its series type or division name — is believed over the boat's own
  flag;
- two such variants that disagree are an error (in the server log), and the copies count
  separately;
- when none is set by the race, the copy with the most boats of the same variant in the boat's
  division decides (a warning in the log).

<h3 id="chart-division">Race Division Chart</h3>

Shows the elapsed time and corrected times for each finisher in the selected division, plotted
against their PF on the x-axis. Three lines are shown:

- **Elapsed** — raw elapsed time. Should slope upward from left to right: faster boats (lower
  PF) finish in less time.
- **PF corrected** — elapsed divided by PF. If the PF is correct for this race, this line
  should be approximately flat (all boats equal-time).
- **RF corrected** — elapsed divided by the Reference Factor. Shows how the certificate-based
  correction compares to the PF correction.

A flat corrected-time line confirms the factor was appropriate for this race. A sloping line
indicates the faster or slower boats systematically out- or under-performed their factor —
possibly due to conditions favouring one end of the fleet, or an outlier performance.

Error bars on the corrected lines (enable with the "Error bars" checkbox) show ±95% confidence
intervals derived from the RF weight. See [Error Bars](Error-Bars) for the math.

**Invert axes** (ticked by default, on both the race and series charts) reverses both axes, so
faster boats are on the right and better (shorter) times are at the top. Untick it for the
conventional orientation; the choice is remembered for the session and kept in share links.

<h4 id="chart-xaxis">Division Charts › X-axis</h4>

The race, series and Compare Boats division charts place each boat at 1/factor across the chart,
so faster boats are on the left. The **X-axis** selector picks the factor:

- **---** — each line at its own factor: PF corrected at 1/PF, RF corrected at 1/RF, elapsed at
  1/BCF. Corrected lines should be level and the elapsed line straight.
- **PF** / **RF** — every line against the boat's PF or RF, fixed before the race. A level
  corrected line means fair handicaps; a slope means a bias between faster and slower boats. Use
  these (or Allocated) to judge fairness.
- **BCF** — against how each boat actually sailed that race. A boat's BCF is par time ÷ its
  elapsed time, so 1/BCF is just its elapsed time rescaled. The elapsed line is then exactly
  straight, but corrected lines slope **up** by construction: a boat that sailed badly is both
  further right and higher, because the same bad night is in both its x and its corrected time.
  Their slope therefore says nothing about fairness, which is why the series **Optimise** button is
  disabled on this axis and the slope summary carries a warning.
- **Allocated** — against the ticked (or last ticked) allocated handicap set; lines corrected by those handicaps
  should be level if they suit the race.

<h2 id="concepts">Concepts</h2>

<h3 id="speed-factor">Speed Factor</h3>

A **speed factor** is the inverse of a time-correction factor: `1 / factor`. Where the factor
multiplies elapsed time to give corrected time (so a fast boat needs a *smaller* factor),
the speed factor scales like a rate — *higher = faster*.

Charts in the app that plot results against a boat's handicap use the speed factor on the
x-axis (`1/PF`, `1/RF`, or `1/Allocated Handicap`). Plotting against `1/factor` rather than
the factor itself has two benefits:

- **Faster boats sit on the right.** The x-axis reads left-to-right slow-to-fast, matching
  intuition.
- **The elapsed-time line is straight, not hyperbolic.** If a class of boats is correctly
  rated, elapsed time is approximately proportional to `1/factor`, so the elapsed line
  becomes a straight ramp and any deviation from straight is visible at a glance.

The corrected-time line is flat when the factor is right for the race; tilt indicates the
faster or slower end of the fleet systematically out- or under-performed their handicap.

See [Factor Design — Time vs Speed Correction Factors](Factor-Design#time-vs-speed) for the
underlying definitions and arithmetic.
