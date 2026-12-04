<p class="byline"><strong>Project By: Lindsay Tang</strong></p>

## Introduction

League of Legends is a widely popular multiplayer online battle arena (MOBA) game developed by Riot Games. First released in 2009, it has since exploded in popularity, attracting millions of players worldwide. Professional play is a key aspect of League, bringing the community together to root for their favorite players and teams. Oracle’s Elixir maintains datasets of professional games played within each year, with multiple columns of valuable information regarding individual player and overall team performance. In the 2022 dataset, there are a total of 150,228 rows representing 12,519 unique games. Each game consists of 10 individual player rows and 2 team rows.

Within the game of League itself, there are many factors that contribute to a win, many of which involve gaining an advantage over the opposing team early on in the game. Players can accumulate gold to purchase stronger items, gain experience (XP) to level up their champions, kill opposing players, and secure various objectives throughout the map. These advantages can allow teams to further extend their leads as the game progresses, a concept commonly referred to as “snowballing.” However, having an early-game advantage does not necessarily guarantee a victory, as teams can make mistakes, lose important objectives, or allow the opposing team to catch up.

Additionally, professional League of Legends is played across numerous regional leagues, each of which may have different playstyles, strategies, and approaches to maintaining a lead. Some leagues may be more effective at converting early-game advantages into victories, while others may be more susceptible to losing their leads.

This leads us to the central question:
How reliable is a 15-minute lead in predicting the outcome of a professional League of Legends game, and does this reliability differ across leagues?

Understanding the relationship between early-game advantages and the final outcome of a game can be valuable to professional players, coaches, analysts, and even casual viewers. For professional teams, identifying which types of early-game advantages are most strongly associated with winning could help inform drafting decisions, gameplay strategies, and coaching. For viewers, this analysis can provide a better understanding of how significant an early-game lead actually is and whether a team that is currently ahead is likely to maintain its advantage.

To answer this question, several relevant columns will be examined and analyzed:

- **`golddiffat15`**: The difference in total gold between a team and its opponent at 15 minutes.
- **`xpdiffat15`**: The difference in total experience points (XP) between a team and its opponent at 15 minutes.
- **`csdiffat15`**: The difference in creep score (CS), a measure of farming, between a team and its opponent at 15 minutes.
- **`killdiffat15`**: The difference in champion kills between a team and its opponent at 15 minutes.
- **`league`**: The professional league in which the game was played.
- **`side`**: Whether the team played on the blue or red side of the map.
- **`result`**: The final outcome of the game for a team, represented by 1 for a win and 0 for a loss.

I will also consider information regarding objectives secured throughout the game to further understand the factors associated with winning. By analyzing these variables, I hope to determine which types of early-game leads are the most reliable indicators of victory and whether their predictive strength varies across professional leagues.

## Data Cleaning and Exploratory Data Analysis

Each row in the raw Oracle’s Elixir file is either one player in a game or a team summary for that game. Because I cared about team leads at 15 minutes, I only kept the team summary rows (`position == "team"`). If I left the player rows in, the same game would show up multiple times and throw off later averages.

A few columns were stored as 0/1 even though they are really true/false outcomes, like `result`, `firstblood`, `firstdragon`, and `firstherald`. I converted those to booleans. For the first-objective columns I used a map instead of a blunt `astype(bool)`, because some values are missing and I did not want missing entries to silently become `True`.

I also changed `gamelength` from seconds into minutes, and I created `killdiffat15` as my kills at 15 minutes minus the opponent’s. That made kill leads easier to compare with gold, XP, and CS leads.

One important cleaning choice tied to how the data is generated: not every league reports full timeline stats. So I kept two versions of the data. `teams` still includes games with missing 15-minute stats, which I needed for the missingness section. `teams_15` only keeps games where `golddiffat15` is present, and that is what I used for EDA, the hypothesis test, and modeling.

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

<p class="plot-title">Distribution of Gold Difference at 15 Minutes</p>
<p class="plot-subtitle">Each game contributes one mirrored pair of team differences</p>
<div class="plot-frame">
  <iframe scrolling="no" src="assets/plots/gold-hist.html" loading="lazy" title="Gold difference histogram"></iframe>
</div>
<p class="plot-caption">Univariate: distribution of gold difference at 15 minutes.</p>
The gold-difference histogram is roughly symmetric around zero. That makes sense, because every game contributes one team that is ahead and one team that is behind by the same amount.

<p class="plot-title">Distribution of Professional Game Lengths (2022)</p>
<p class="plot-subtitle">Most pro games end between 30 and 40 minutes</p>
<div class="plot-frame">
  <iframe scrolling="no" src="assets/plots/game-length-hist.html" loading="lazy" title="Game length histogram"></iframe>
</div>
<p class="plot-caption">Univariate: distribution of professional game lengths in 2022.</p>
Game length is skewed toward the middle of the range, with most pro games ending somewhere around 30 to 40 minutes. Pros are especially good at assessing when a situation can be pushed into a win, so games are not typically dragged out since they are able to push a lead into a win.

<p class="plot-title">Gold at 15 Minutes Separates Winners from Losers</p>
<p class="plot-subtitle">Team gold difference at 15 minutes in 2022 pro play</p>
<div class="plot-frame plot-frame--legend plot-frame--wide">
  <iframe scrolling="no" src="assets/plots/gold-box.html" loading="lazy" title="Gold difference winners vs losers"></iframe>
</div>
<p class="plot-caption">Bivariate: gold difference at 15 minutes for winning vs. losing teams.</p>
Looking at gold difference by outcome, winning teams are usually already ahead at 15 minutes, and losing teams are usually behind. With more gold early on, game-changing items can be bought sooner which would ultimately convert into a win. The medians sit around +1.6k gold for wins and -1.6k for losses, so the early gold gap is clearly tied to who closes the game.

<p class="plot-title">How Much Does a 15-Minute Gold Lead Matter?</p>
<p class="plot-subtitle">Win rate by gold lead or deficit at 15 minutes (2022)</p>
<div class="plot-frame plot-frame--wide">
  <iframe scrolling="no" src="assets/plots/gold-buckets.html" loading="lazy" title="Win rate by gold lead size"></iframe>
</div>
<p class="plot-caption">Bivariate: win rate by size of the 15-minute gold lead or deficit.</p>
A tiny lead (0 to 1k) only wins about 57% of the time, but a 5k+ lead wins about 97% of the time. So it is not just being ahead that matters, the size of the lead matters as well.

<p class="plot-title">How Reliable Is a 15-Minute Lead in Each League?</p>
<p class="plot-subtitle">Win rate of teams ahead at 15 minutes, by lead type</p>
<div class="plot-frame plot-frame--wide plot-frame--legend">
  <iframe scrolling="no" src="assets/plots/league-leads.html" loading="lazy" title="Lead reliability by league"></iframe>
</div>
<p class="plot-caption">Bivariate: how often each type of 15-minute lead converts into a win, by league.</p>
I also compared lead types across leagues. Gold leads usually convert into wins more reliably than CS leads, and some leagues look “safer” once a team gets ahead. PCS and VCS convert early leads more often than CBLOL or LCK, which is what pushed me toward the hypothesis test later.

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

This table is one of the cleanest summaries of the whole project. Across these leagues, being ahead in gold at 15 minutes is associated with win rates from about 68% in CBLOL up to about 81% in PCS. That gap is big enough that it felt worth testing formally, instead of just saying “regions feel different.”

## Assessment of Missingness

I think the ban columns (`ban1` through `ban5`) are the best **NMAR** candidates in this dataset. Even in some games marked complete, a ban can still be missing. In pro drafts, a team sometimes intentionally skips a ban, so the missingness can depend on the value itself: there was no ban to record because the team chose not to make one. Extra draft logs that separate intentional skips from timer losses would help turn that into MAR.

The 15-minute stats are different. `golddiffat15` is **not** NMAR, and it is also not missing by design. Those gold differences existed in the games. They just were not recorded for some leagues. In other words, the value cannot be recovered from the other columns, and the missingness comes from the data collection process rather than from the gold value itself.

To check dependency, I ran permutation tests on whether `golddiffat15` is missing. Missingness clearly depends on `league` (TVD ≈ 0.99, p ≈ 0), which matches what we know about Oracle’s Elixir: some leagues, like LPL and LDL, do not provide full timeline feeds. Missingness does **not** appear to depend on `towers` (observed difference ≈ 0.083, p ≈ 0.15). So I treat `golddiffat15` as **MAR** with respect to `league`.

<p class="plot-title">Missingness vs. Towers: Permutation Test</p>
<p class="plot-subtitle">Absolute difference in mean towers destroyed, missing vs. not missing</p>
<div class="plot-frame">
  <iframe scrolling="no" src="assets/plots/missingness.html" loading="lazy" title="Missingness permutation test"></iframe>
</div>
<p class="plot-caption">Permutation test: does missingness of 15-minute gold stats depend on towers destroyed?</p>

## Hypothesis Testing

I wanted to test whether a 15-minute gold lead is equally reliable in LCK and VCS.

**Null Hypothesis:** Among teams leading in gold at 15 minutes, the win rate is the same in LCK and VCS, and any observed difference is due to random chance.

**Alternative Hypothesis:** The win rates are different.

**Test Statistic:** the absolute difference in win rate between the two leagues.  
**Significance Level:** 0.05.

I used a two-sided absolute difference because I was asking whether the rates differ at all, not whether one specific league is higher before looking at the result. Absolute difference is a good fit for that question because large gaps in either direction count as evidence against the null.

In the sample, teams ahead at 15 minutes won about 72.4% of the time in LCK and about 80.6% of the time in VCS, so the observed difference was about 0.082. The permutation test gave p ≈ 0.006. Since that is below 0.05, I reject the null. The data suggest that a 15-minute gold lead converts into a win at different rates in LCK and VCS. In this sample VCS looks higher, but because the test was two-sided, the test itself only supports that the rates differ.

<p class="plot-title">LCK vs. VCS Gold-Lead Reliability</p>
<p class="plot-subtitle">Permutation distribution of |win-rate difference| among teams ahead at 15</p>
<div class="plot-frame">
  <iframe scrolling="no" src="assets/plots/hypothesis.html" loading="lazy" title="Hypothesis test permutation distribution"></iframe>
</div>
<p class="plot-caption">Empirical distribution of the absolute win-rate difference under the null.</p>

## Framing a Prediction Problem

I framed the prediction problem as: can the first 15 minutes of a pro game tell us which team wins?

This is a **binary classification** problem. The response variable is `result` (win or loss). I chose that because the whole project is about whether early leads actually convert into wins, so predicting the final outcome felt like the most direct way to measure that.

I evaluate the model with **accuracy**. The classes are perfectly balanced, since every game has exactly one winning team and one losing team, so a wrong guess in either direction is equally bad. That made accuracy a cleaner fit than F1-score here.

The time of prediction is 15 minutes into the game. That means I only allow features that would already be known by then, like early lead stats, side, and early objectives. I do not use late-game information like final towers, barons, or end-of-game gold.

## Baseline Model

My baseline is a logistic regression model inside a single `sklearn` pipeline. It uses two features:

- `golddiffat15` (quantitative), left as-is  
- `side` (nominal: Blue/Red), one-hot encoded with `OneHotEncoder(drop='first')`

I split the data 75/25 by `gameid`, not by individual rows, so both teams from the same game stay in the same set. That way the model is always evaluated on games it has never seen.

The baseline got about 74.1% accuracy on the training set and about 74.7% on the test set. That is clearly better than a coin flip. At the same time, I would not call it a strong model yet. Just predicting that the team ahead in gold at 15 minutes wins already lands around 74%, so the baseline is mostly learning that simple rule.

## Final Model

Before tuning, I planned to search over decision-tree depth and split size, plus logistic regression’s regularization strength `C`. I did that while also deciding which features to keep. I built four candidate feature sets, each one adding another group of early-game information, and I used `GridSearchCV` with 5-fold cross-validation on the training data only.

The engineered features were:

- An “ahead in gold” indicator from a `Binarizer` at 0, because win rate jumps when a team crosses from behind to ahead  
- An early objective count from a `FunctionTransformer`, combining first blood, first dragon, and first herald into one 0–3 measure of early map control  
- `StandardScaler` on the lead columns, because logistic regression’s regularization penalizes coefficients together and gold is on a totally different scale from kill difference  
- A league group encoding as one more candidate, since Step 4 suggested leads may convert differently by region

The search picked **logistic regression with `C = 0.01`** and feature set 3: gold/XP/CS/kill leads, side, the ahead-in-gold flag, and the early objective count. Adding the XP, CS, and kill leads helped the most. Adding league on top basically did not help, which was interesting after the hypothesis test. It suggests that once you already know the size of the lead, the league label itself does not add much predictive signal.

Compared with the baseline, cross-validation accuracy went from about 74.0% to 75.1%, and test accuracy went from about 74.7% to 75.0%. The improvement is real but small. That fits the story of the data: gold at 15 minutes already captures a lot of what the early game is telling you, and a big chunk of the remaining outcomes is decided after the 15-minute mark.

<p class="plot-title">Hyperparameter Search Results by Feature Set</p>
<p class="plot-subtitle">5-fold CV accuracy for each feature set and model</p>
<div class="plot-frame plot-frame--wide plot-frame--legend">
  <iframe scrolling="no" src="assets/plots/model-search.html" loading="lazy" title="Model search comparison"></iframe>
</div>
<p class="plot-caption">Cross-validation accuracy for each feature set and model after hyperparameter search.</p>

## Fairness Analysis

For fairness, I asked whether the final model is less accurate on major-region games than on other leagues.

- **Group X:** games from LCK, LEC, and LCS  
- **Group Y:** games from all other leagues  
- **Evaluation Metric:** accuracy, for the same reason as before: the classes are balanced, and both kinds of mistakes matter equally

**Null Hypothesis:** The model is fair. Accuracy for LCK/LEC/LCS games and for other leagues is roughly the same, and any difference is due to random chance.

**Alternative Hypothesis:** The model is unfair. Accuracy for LCK/LEC/LCS games is lower than for other leagues.

**Test Statistic:** accuracy(other leagues) − accuracy(LCK/LEC/LCS)  
**Significance Level:** 0.05

I kept this one-sided because the concern going in was that major leagues might be harder to predict if those games are more even and leads are less decisive there.

In the test set, accuracy was about 0.011 lower on the major leagues. The permutation test gave p ≈ 0.33. Since that is well above 0.05, I fail to reject the null. The model is a little less accurate on LCK/LEC/LCS games in this sample, but that gap is still consistent with random chance. I do not have evidence that the model is unfair to those leagues.

<p class="plot-title">Fairness Check: Accuracy by League Group</p>
<p class="plot-subtitle">Permutation distribution of accuracy(Other) − accuracy(LCK/LEC/LCS)</p>
<div class="plot-frame">
  <iframe scrolling="no" src="assets/plots/fairness.html" loading="lazy" title="Fairness permutation test"></iframe>
</div>
<p class="plot-caption">Permutation test of the accuracy gap between major and other leagues.</p>
