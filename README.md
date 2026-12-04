<p class="byline"><strong>Project By: Lindsay Tang</strong></p>

## Introduction

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li>2022 Oracle’s Elixir pro match data — what it is, why esports / early-game snowballs matter</li>
    <li>Dataset size: 150,228 rows · 12,519 games · each game = 10 player rows + 2 team rows</li>
    <li>Central question: how reliable is a 15-minute lead, and does that reliability differ by league?</li>
    <li>Why care: draft / coaching / “when is a lead safe?” / region style differences</li>
    <li>Relevant columns to name: <code>golddiffat15</code>, <code>xpdiffat15</code>, <code>csdiffat15</code>, <code>killdiffat15</code>, early objectives, <code>league</code>, <code>side</code>, <code>result</code></li>
  </ul>
</details>

## Data Cleaning and Exploratory Data Analysis

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li>Kept only team summary rows (<code>position == "team"</code>) — avoids double-counting players</li>
    <li>Turned <code>result</code> / first-objective flags into bools (careful with NaNs)</li>
    <li>Game length → minutes; built <code>killdiffat15</code></li>
    <li>Kept a separate <code>teams_15</code> frame with non-missing 15-minute stats for EDA / modeling</li>
    <li>Full <code>teams</code> frame kept for missingness (LPL etc. still present)</li>
  </ul>
</details>

### Cleaned data (first rows)

<div class="table-scroll" role="region" aria-label="Cleaned data sample" tabindex="0">
<table>
  <thead>
    <tr>
      <th>gameid</th>
      <th>league</th>
      <th>side</th>
      <th>result</th>
      <th>gamelength</th>
      <th>golddiffat15</th>
      <th>xpdiffat15</th>
      <th>killdiffat15</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>ESPORTSTMNT01_2690210</td>
      <td>LCKC</td>
      <td>Blue</td>
      <td>False</td>
      <td>28.55</td>
      <td>107</td>
      <td>-1617</td>
      <td>-1</td>
    </tr>
    <tr>
      <td>ESPORTSTMNT01_2690210</td>
      <td>LCKC</td>
      <td>Red</td>
      <td>True</td>
      <td>28.55</td>
      <td>-107</td>
      <td>1617</td>
      <td>1</td>
    </tr>
    <tr>
      <td>ESPORTSTMNT01_2690219</td>
      <td>LCKC</td>
      <td>Blue</td>
      <td>False</td>
      <td>35.23</td>
      <td>-1763</td>
      <td>-906</td>
      <td>-2</td>
    </tr>
    <tr>
      <td>ESPORTSTMNT01_2690219</td>
      <td>LCKC</td>
      <td>Red</td>
      <td>True</td>
      <td>35.23</td>
      <td>1763</td>
      <td>906</td>
      <td>2</td>
    </tr>
    <tr>
      <td>ESPORTSTMNT01_2690227</td>
      <td>LCKC</td>
      <td>Blue</td>
      <td>True</td>
      <td>32.87</td>
      <td>1191</td>
      <td>2298</td>
      <td>2</td>
    </tr>
  </tbody>
</table>
</div>

<details class="write-guide" open>
  <summary>Plot takeaways to flesh out</summary>
  <ul>
    <li>Gold-diff histogram ≈ symmetric — each game mirrored for the two teams</li>
    <li>Game lengths clustered ~30–40 min</li>
    <li>Box plot: winners sit above even gold at 15; losers below (median about ±1.6k)</li>
    <li>Bucket chart: tiny lead ~57% win rate → 5k+ lead ~97%</li>
    <li>League chart: gold usually most reliable lead; PCS / VCS convert leads more than CBLOL / LCK</li>
  </ul>
</details>

<p class="plot-title">Distribution of Gold Difference at 15 Minutes</p>
<p class="plot-subtitle">Each game contributes one mirrored pair of team differences</p>
<div class="plot-frame">
  <iframe src="assets/plots/gold-hist.html" loading="lazy" title="Gold difference histogram"></iframe>
</div>
<p class="plot-caption">Univariate: distribution of gold difference at 15 minutes.</p>

<p class="plot-title">Distribution of Professional Game Lengths (2022)</p>
<p class="plot-subtitle">Most pro games end between 30 and 40 minutes</p>
<div class="plot-frame">
  <iframe src="assets/plots/game-length-hist.html" loading="lazy" title="Game length histogram"></iframe>
</div>
<p class="plot-caption">Univariate: distribution of professional game lengths in 2022.</p>

<p class="plot-title">Gold at 15 Minutes Separates Winners from Losers</p>
<p class="plot-subtitle">Team gold difference at 15 minutes in 2022 pro play</p>
<div class="plot-frame plot-frame--legend plot-frame--wide">
  <iframe src="assets/plots/gold-box.html" loading="lazy" title="Gold difference winners vs losers"></iframe>
</div>
<p class="plot-caption">Bivariate: gold difference at 15 minutes for winning vs. losing teams.</p>

<p class="plot-title">How Much Does a 15-Minute Gold Lead Matter?</p>
<p class="plot-subtitle">Win rate by gold lead or deficit at 15 minutes (2022)</p>
<div class="plot-frame plot-frame--wide">
  <iframe src="assets/plots/gold-buckets.html" loading="lazy" title="Win rate by gold lead size"></iframe>
</div>
<p class="plot-caption">Bivariate: win rate by size of the 15-minute gold lead or deficit.</p>

<p class="plot-title">How Reliable Is a 15-Minute Lead in Each League?</p>
<p class="plot-subtitle">Win rate of teams ahead at 15 minutes, by lead type</p>
<div class="plot-frame plot-frame--wide plot-frame--legend">
  <iframe src="assets/plots/league-leads.html" loading="lazy" title="Lead reliability by league"></iframe>
</div>
<p class="plot-caption">Bivariate: how often each type of 15-minute lead converts into a win, by league.</p>

### Interesting aggregate

Win rate when behind vs. ahead in gold at 15 minutes:

| league | Win Rate When Behind | Win Rate When Ahead |
| --- | --- | --- |
| CBLOL | 0.321 | 0.679 |
| LCK | 0.276 | 0.724 |
| LEC | 0.276 | 0.724 |
| LCS | 0.261 | 0.739 |
| LJL | 0.233 | 0.767 |
| VCS | 0.194 | 0.806 |
| PCS | 0.187 | 0.813 |

<details class="write-guide" open>
  <summary>What to say about the table</summary>
  <ul>
    <li>Ahead-in-gold win rate ranges ~68% (CBLOL) → ~81% (PCS)</li>
    <li>Sets up Step 4: is LCK vs VCS difference “real” or noise?</li>
  </ul>
</details>

## Assessment of Missingness

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li><strong>NMAR candidate:</strong> ban columns — some missing even in “complete” games; maybe intentional skipped ban → missingness depends on the value itself · say the word <strong>NMAR</strong></li>
    <li>Extra data that would help: official draft logs (skip vs. timer loss)</li>
    <li><code>golddiffat15</code> itself is <strong>not</strong> NMAR / not missing by design — the lead existed, just wasn’t recorded for some leagues</li>
    <li>Dependency tests: depends on <code>league</code> (TVD ≈ 0.99, p ≈ 0) · does not depend on <code>towers</code> (diff ≈ 0.083, p ≈ 0.15)</li>
    <li>Conclusion label: <strong>MAR</strong> with respect to <code>league</code> (LPL / LDL / etc. lack timeline feeds)</li>
  </ul>
</details>

<p class="plot-title">Missingness vs. Towers: Permutation Test</p>
<p class="plot-subtitle">Absolute difference in mean towers destroyed, missing vs. not missing</p>
<div class="plot-frame">
  <iframe src="assets/plots/missingness.html" loading="lazy" title="Missingness permutation test"></iframe>
</div>
<p class="plot-caption">Permutation test: does missingness of 15-minute gold stats depend on towers destroyed?</p>

## Hypothesis Testing

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li>Null: among teams ahead in gold at 15, LCK and VCS win rates the same; observed gap = chance</li>
    <li>Alt: win rates differ (two-sided)</li>
    <li>Statistic: absolute difference in win rate · α = 0.05</li>
    <li>Observed ≈ 0.082 (LCK ~72.4% vs VCS ~80.6%) · p ≈ 0.006 → reject null</li>
    <li>Careful language: evidence rates differ · sample has VCS higher · two-sided test ≠ proof of direction</li>
  </ul>
</details>

<p class="plot-title">LCK vs. VCS Gold-Lead Reliability</p>
<p class="plot-subtitle">Permutation distribution of |win-rate difference| among teams ahead at 15</p>
<div class="plot-frame">
  <iframe src="assets/plots/hypothesis.html" loading="lazy" title="Hypothesis test permutation distribution"></iframe>
</div>
<p class="plot-caption">Empirical distribution of the absolute win-rate difference under the null.</p>

## Framing a Prediction Problem

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li>Predict <code>result</code> (win / loss) · <strong>binary classification</strong></li>
    <li>Metric: accuracy · classes perfectly balanced (1 winner + 1 loser per game) · why not F1</li>
    <li>Time of prediction: 15 minutes in · only features known by then</li>
    <li>No end-game stats, no post-15 towers / barons, etc.</li>
  </ul>
</details>

## Baseline Model

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li>Logistic regression in one <code>sklearn</code> pipeline</li>
    <li>Features: <code>golddiffat15</code> (quantitative) · <code>side</code> (nominal, one-hot)</li>
    <li>Split 75/25 <strong>by game</strong> so both teams stay together</li>
    <li>~74.1% train · ~74.7% test</li>
    <li>“Good” vs 50% coin flip · but basically the ahead-in-gold rule (~74%)</li>
  </ul>
</details>

## Final Model

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li>Tuned while choosing features: 4 feature sets × (decision tree + logistic regression) via <code>GridSearchCV</code></li>
    <li>Hyperparams: tree <code>max_depth</code> / <code>min_samples_split</code> · logreg <code>C</code></li>
    <li>Engineered: ahead-in-gold (<code>Binarizer</code>) · early objective count · <code>StandardScaler</code> on leads · league group tried</li>
    <li>Why scaler matters here: regularization + mixed units (gold thousands vs kill diffs)</li>
    <li>Winner: logistic regression, <code>C = 0.01</code>, feature set 3 (leads + side + ahead-in-gold + objective count)</li>
    <li>League group did <em>not</em> help much — interesting vs Step 4</li>
    <li>CV 74.0% → 75.1% · test 74.7% → 75.0% · small gain because gold already carries most early-game signal</li>
  </ul>
</details>

<p class="plot-title">Hyperparameter Search Results by Feature Set</p>
<p class="plot-subtitle">5-fold CV accuracy for each feature set and model</p>
<div class="plot-frame plot-frame--wide plot-frame--legend">
  <iframe src="assets/plots/model-search.html" loading="lazy" title="Model search comparison"></iframe>
</div>
<p class="plot-caption">Cross-validation accuracy for each feature set and model after hyperparameter search.</p>

## Fairness Analysis

<details class="write-guide" open>
  <summary>What to write here (scratch notes)</summary>
  <ul>
    <li>Group X: LCK / LEC / LCS · Group Y: all other leagues</li>
    <li>Metric: accuracy · null = fair (same accuracy, gap = chance) · alt = major leagues lower accuracy</li>
    <li>Statistic: accuracy(other) − accuracy(major) · α = 0.05</li>
    <li>Observed ≈ 0.011 · p ≈ 0.33 → fail to reject null</li>
    <li>Slightly worse on major leagues in the sample, but consistent with chance · no evidence of unfairness</li>
  </ul>
</details>

<p class="plot-title">Fairness Check: Accuracy by League Group</p>
<p class="plot-subtitle">Permutation distribution of accuracy(Other) − accuracy(LCK/LEC/LCS)</p>
<div class="plot-frame">
  <iframe src="assets/plots/fairness.html" loading="lazy" title="Fairness permutation test"></iframe>
</div>
<p class="plot-caption">Permutation test of the accuracy gap between major and other leagues.</p>

---

<details class="write-guide">
  <summary>Before you submit (site checklist)</summary>
  <ul>
    <li>Turn each dashed “scratch notes” box into real prose · then delete / collapse the guides</li>
    <li>Confirm every iframe loads on the live GitHub Pages URL</li>
    <li>Do <strong>not</strong> push the analysis notebook or the raw CSV to this public repo</li>
    <li>Paste the live URL into the notebook header cell</li>
  </ul>
</details>
