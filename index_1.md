---
layout: default
---

**By Laura Yuan**

## Introduction

Your phone constantly records small, "boring" facts about itself: whether it's charging, how full the battery is, whether it's on Wi-Fi, whether the ringer is silenced. Apps can often read these signals without asking for any special permission. This project asks:

> **Using only low-sensitivity phone-state signals — no GPS, no microphone, no motion sensors — how well can we tell whether someone is sleeping, sitting, or walking?**

If the answer is "pretty well," then these innocent-looking signals quietly reveal a person's daily routine, which is a privacy concern most people don't usually think about.

The data comes from the **UCSD ExtraSensory dataset**. It includes in-the-wild phone and smartwatch data from 60 UCSD users, where each row is one minute of one person's life, paired with activity labels the users reported themselves. I used **5 users**, which gives **17,086 labeled minutes** after cleaning.

Relevant columns:

| Column | Meaning |
| --- | --- |
| `activity` | What the person was doing that minute: sleeping, sitting, or walking (built from the `label:` columns) |
| `battery_state` | charging, full, discharging, or unplugged |
| `battery_level` | Battery level from 0 to 1 |
| `wifi_status` | Whether the phone could reach Wi-Fi |
| `ringer_mode` | Normal, silent, or silent with vibrate (not recorded on some phones) |
| `app_state` | Whether the data-collection app was active, in the background, etc. (not recorded on some phones) |
| `uuid` | Anonymized user ID |
| `timestamp` | Unix time of the minute |

## Data Cleaning and Exploratory Data Analysis

**Cleaning steps, and why:**

1. **Loaded 5 of 60 users.** The data comes as one compressed file per person; loading all 60 at one-minute resolution is slow and memory-heavy, so I combined the first 5, which yields 23,689 minutes.
2. **Built a single `activity` column.** Users could tick several labels at once, which is not beneficial for our analysis purposes. I kept only minutes where *exactly one* of SLEEPING, SITTING, or FIX_walking was true. I skipped labels that are places (`OR_indoors`, `LOC_home`), describe the phone rather than the person (`PHONE_ON_TABLE`), or overlap heavily with another choice (`LYING_DOWN` is true for almost every sleeping minute).
3. **Collapsed one-hot columns into single columns with real `NaN`s.** Each phone signal was stored as several 0/1 columns, including a `missing` column. I turned each group into one readable column and converted "missing" to `NaN`, so missingness can be studied directly.
4. **Filled `battery_plugged` with "none" when unplugged.** No plug type is recorded when the phone isn't plugged in. This belongs to missing by design among all categories of missingness, since it is not unknown data.
5. **Created `plugged_in`** (True if charging *or* full) and **`hour`** (local time from the timestamp). A phone charged overnight usually reports "full," not "charging," so `plugged_in` captures being on a charger better than "charging" alone.

Here are the first few rows of the cleaned data:

| uuid | hour | activity | app_state | battery_state | plugged_in | ringer_mode | wifi_status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 00EABED2… | 14 | sitting | inactive | charging | True | NaN | reachable_via_wifi |
| 00EABED2… | 14 | sitting | active | charging | True | NaN | reachable_via_wifi |
| 00EABED2… | 14 | sitting | active | charging | True | NaN | reachable_via_wifi |
| 00EABED2… | 14 | sitting | active | charging | True | NaN | reachable_via_wifi |
| 00EABED2… | 14 | sitting | inactive | unplugged | False | NaN | reachable_via_wifi |

### Univariate Analysis

Sitting makes up most labeled minutes (about 58%), sleeping about 27%, and walking about 14%. This class imbalance matters later during modeling, since a model that always guesses "sitting" would already be 58% accurate.

<iframe src="assets/activity_counts.html" width="800" height="500" frameborder="0"></iframe>

### Bivariate Analysis

The phone's state looks very different across activities. Phones are plugged in during most sleeping minutes, while walking phones are more often off Wi-Fi.

<iframe src="assets/signals_by_activity.html" width="800" height="500" frameborder="0"></iframe>

Activities follow the clock. Data shows sleeping clusters overnight. Because time of day alone would predict sleep without using any phone behavior, I left it out of the models.

<iframe src="assets/hour_by_activity.html" width="800" height="500" frameborder="0"></iframe>

### Interesting Aggregates

Share of minutes in each battery state, by activity (each row sums to 1):

| activity | charging | discharging | full | unplugged |
| --- | --- | --- | --- | --- |
| sitting | 0.239 | 0.327 | 0.032 | 0.403 |
| sleeping | 0.271 | 0.001 | 0.619 | 0.110 |
| walking | 0.083 | 0.695 | 0.002 | 0.219 |

Sleeping phones are mostly **full** (left on a charger overnight), walking phones are mostly **discharging**, and sitting is mixed. A single phone setting already says a lot about what its owner is doing.

## Assessment of Missingness

**NMAR.** I believe the self-reported **activity labels** are likely **NMAR**. Users had to tag what they were doing themselves, and whether they tagged a minute probably depends on the activity itself. For example, someone asleep or mid-run is less likely to report than someone sitting with their phone. Extra data, such as a log of when the app prompted users and they ignored it, could explain this missingness and make it MAR.

**Missingness dependency.** I analyzed `ringer_mode`, which is missing for about 56% of minutes. Looking at each user separately shows why: for 3 of the 5 users it is missing 100% of the time, and for the other 2 almost never. The missingness reflects which phone or app setup a person had.

I ran permutation tests using total variation distance (TVD) as the test statistic, at a 0.05 significance level:

| Missingness of `ringer_mode` vs. | Observed TVD | p-value | Conclusion |
| --- | --- | --- | --- |
| `activity` | 0.195 | ≈ 0.000 | Depends on it |
| `uuid` (user) | 1.000 | ≈ 0.000 | Depends on it |
| `on_the_phone` | 0.0003 | 0.818 | No evidence it depends on it |

The dependence on activity likely comes through the user, since different users have different activity mixes. Being on a call is rare in the data, so that permutation test has limited power. Note that the result means "no evidence of dependence," not proof of independence.

<iframe src="assets/missingness_ringer_activity.html" width="800" height="500" frameborder="0"></iframe>

## Hypothesis Testing

**Question:** Are phones plugged in more often while their owners sleep than while they sit?

- **Null hypothesis:** The proportion of minutes a phone is plugged in is the same during sleeping and sitting; any difference is due to chance.
- **Alternative hypothesis:** Phones are plugged in a higher proportion of minutes during sleeping than during sitting.
- **Test statistic:** difference in proportions plugged in (sleeping − sitting). It's one-sided because the alternative has a direction, and a proportion is the natural summary of a True/False variable.
- **Significance level:** 0.05, using a permutation test (5,000 shuffles of the activity labels), which makes no assumptions about the data's shape.

**Result:** phones were plugged in during 88.9% of sleeping minutes vs. 27.0% of sitting minutes (difference 0.619). The p-value was approximately 0, so I **reject the null hypothesis**. The data is consistent with phones being plugged in more often during sleep.

<iframe src="assets/hypothesis_test.html" width="800" height="500" frameborder="0"></iframe>

## Framing a Prediction Problem

I predict each minute's **activity** (sleeping, sitting, or walking). This is **multiclass classification**.

- **Why this response variable:** it is the everyday routine that phones could quietly infer, which ties back to the privacy question we want to explore in the first place.
- **Metric: macro-averaged F1.** Classes are imbalanced (sitting is about 58%), so accuracy would reward always guessing "sitting." Macro F1 computes F1 for each class and averages them, so poor performance on walking or sleeping is penalized.
- **Information at time of prediction:** only the phone's state at that minute and during the previous 10 minutes. I excluded motion, audio, and location sensors (to keep the "innocent signals" premise) and time of day (it predicts sleep without using phone behavior).

## Baseline Model

A decision tree (max depth 4) inside one sklearn Pipeline. It uses two features, both **nominal** (0 quantitative, 0 ordinal): `battery_state` and `wifi_status`, each one-hot encoded inside the Pipeline. Both are available for every user. I used a 75% / 25% train/test split.

**Test macro F1: 0.61.** Per class, F1 is 0.80 for sitting, 0.72 for sleeping, and 0.30 for walking. It struggles with walking as battery and Wi-Fi alone can't tell a phone in a walking pocket from one unplugged on a desk. This is not a good model yet since it misses most walking minutes.

## Final Model

I added features that describe the **last 10 minutes** of each user's phone history (looking only backward but not forward, so they're known at prediction time):

- `plugged_frac_10min`: fraction of the last 10 minutes on a charger. Sleep means long, steady charging (0.89 average during sleep vs. 0.10 during walking).
- `wifi_switches_10min`: Wi-Fi connects and disconnects in the last 10 minutes. Moving between places drops and regains Wi-Fi (0.73 average during walking vs. 0.03 during sleep).
- `battery_change_10min`: battery drains while walking and holds steady on a charger.

I also added `battery_level` (numerical), `battery_plugged`, `app_state`, and `ringer_mode`, with "not recorded" as its own category, since the missingness analysis showed that missingness is informative.

In total the final model uses 9 features: 4 quantitative (`battery_level` and the three history features, with missing values filled with the column median) and 5 nominal (`battery_state`, `wifi_status`, `battery_plugged`, `app_state`, `ringer_mode`, one-hot encoded), all in one Pipeline.

The model is a **Random Forest**. I tuned it with `GridSearchCV` (3-fold cross-validation on the training set, scored by macro F1). `max_depth` ∈ {5, 10, 20} and `min_samples_leaf` ∈ {1, 10} control how closely each tree fits the training data, and `n_estimators` ∈ {100, 200} sets how many trees are averaged. The best combination was max depth 20, 200 trees, minimum leaf size 1.

**Test macro F1: 0.81** (up from 0.61), evaluated on the same test set as the baseline. F1 improved for every class: sitting 0.80 → 0.87, sleeping 0.72 → 0.84, and walking 0.30 → 0.73, which is the largest gain out of all three.

<iframe src="assets/baseline_vs_final.html" width="800" height="500" frameborder="0"></iframe>

## Fairness Analysis

Does the model work equally well for different kinds of phones?

- **Group X:** minutes from phones that record ringer and app state. **Group Y:** minutes from phones that don't (see Assessment of Missingness).
- **Evaluation metric:** macro F1.
- **Null hypothesis:** the model is fair. Its macro F1 is the same for both groups, and any difference is due to chance.
- **Alternative hypothesis:** the model is unfair. Its macro F1 differs between the groups.
- **Test statistic:** absolute difference in macro F1. **Significance level:** 0.05. Permutation test with 500 shuffles of the group labels.

**Result:** macro F1 was 0.844 for Group X and 0.777 for Group Y (gap 0.067), with a p-value of approximately 0. I **reject the null hypothesis**; the evidence suggests the model performs worse for phones that don't record ringer and app state, likely because it has less information about them.
