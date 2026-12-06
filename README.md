# Hawaii Business Analytics Customer Engagement and Rating Prediction
Zhuolin Kuang (z5kuang@ucsd.edu)

## Introduction
This project is an observational data analysis of Google Maps reviews and business information for locations in Hawaii. A business response is one visible form of customer engagement. How frequent they respond, how quickly they resopnd, and the tone of their replies may vary with the kind of business and may be associated with their overall ratings. Understanding these patterns can describe how engagement and public review outcomes move together and determine whether active customer engagement measurably improves business performance. Therefore, in this project, I will examine data from Google Local dataset, which contains reviews and business metadata collected through September 2021 in Hawaii and explore the relationship between business response behaviors (response time and response sentiment) and customer ratings.

With this motivation, my central research question for this project is: **Across Hawaii businesses, are the Google-listed customer average ratings of a business associated with its response delay, and response sentiment? If so, do these associations vary by location of business (ZIP code)?**

Response delay will be determined by the median difference between the response timestamp and review timestamp, calculated only for valid responses with nonnegative delay. Response sentiment will be measured with the VADER sentiment score for the response text, and averaged by business. Additionally, I will extract the five-digit ZIP code from each business’s address when available. However, ZIP code may not capture every meaningful difference between locations because some ZIP codes may have too few businesses for reliable comparisons. 

The two files (datasets) I used are:
1. The Hawaii 10-core review file: 1,504,347 rows, one per review. "10-core" means the file only keeps users and businesses with at least 10 reviews each. This makes the data more manageable, but it leaves out lightly reviewed businesses and reviewers, so my findings describe this subset rather than every Hawaii business. The relevant columns are:

| Column | Description |
|---|---|
| `gmap_id` | Unique ID of the business being reviewed; used to join with the metadata and to group reviews by business |
| `time` | When the review was posted (Unix time in milliseconds) |
| `resp` | The business's reply, if any: a dictionary with the reply `text` and its `time` (Unix milliseconds), or missing if there was no reply |
| `text` | The written review (missing when the reviewer left only a star rating) |
| `pics` | Photos attached to the review (missing when there are none) |

2. The business metadata file: 21,507 rows, one per business listing. The relevant columns are:

| Column | Description |
|---|---|
| `gmap_id` | Unique ID of the business |
| `avg_rating` | The Google-listed average rating of the business, from 1 to 5 stars |
| `address` | The business address, from which I extract a five-digit ZIP code |

## Data Cleaning and EDA
###  Data Cleaning
To turn review-level records into one row per business for later analysis, I cleaned the data in the following steps:
1. First, I merged reviews with business metadata. Since the metadata file lists some businesses more than once, meaning the same gmap_id appears in several rows, I dropped the duplicates rows and kept the first row for each gmap_id. And then I left-joined the metadata onto the reviews, so every review keeps its business's rating and address. The merge kept all 1504347 reviews.
2. Then I extracted the reply text and reply time from resp which holds a dictionary only when the business replied, so a missing resp means no reply. I pulled the text and time out of each dictionary into separate columns and added a flag for whether a replay was recorded.
3. Next, I computed response delay and removed impossible values. I converted both timestamps from Unix milliseconds to datetimes and took the difference in hours. Some replies are timestamped before the review they answer, which can't happen if the review came first. The most likely explanation is that the reviewer edited the review after the business replied, which updates the review's timestamp. Since the original review time can't be recovered, I set these negative delays to NaN rather than guess. The reply still counts as a reply and keeps its sentiment score; only its timing is treated as unknown. Because I later take each business's median over its valid delays, most affected businesses still get a delay. 
4. Next, I calculated the reply sentiment score with VADER. VADER is a rule-based sentiment model built for short, informal text like reviews and replies. Its compound score runs from −1 (very negative) to +1 (very positive). I scored every reply that has text.
5. Then I extracted the ZIP codes. I used a regular expression to pull the last five-digit number starting with 967 or 968 (Hawaii's ZIP prefixes) from each address. 
6. Finally, I aggregated all data to one row per business. Grouping by gmap_id, I computed each business's ZIP code, Google average rating, median valid response delay, mean reply sentiment, number of replies, number of reviews, and response rate (replies/reviews). I also added a responded flag and log_delay, the base-10 log of the median delay (explained below). I used the median for delay because a single reply posted months late would pull a mean far away from how the business usually behaves.

Two things about this process matter for the rest of the analysis. First, avg_rating is Google's overall rating for the business, computed by Google over all its reviews, not just the reviews in this 10-core file. Second, delay and sentiment only exist for businesses that replied at least once (28% of businesses). I leave them missing for the other 72% rather than filling them with 0, because a business that never replied has no reply to time or score.

The first five rows of the cleaned business-level DataFrame:

| gmap_id | zip_code | avg_rating | response_delay_hours | response_sentiment | response_count | review_count | response_rate | responded | log_delay |
|:---|:---|---:|---:|---:|---:|---:|---:|:---|---:|
| 0x0:0x9edcb14b0cf1ec04 | 96813 | 4.2 | 360.27 | 0.85 | 21 | 22 | 0.95 | True | 2.56 |
| 0x1150a1a2df43910f:0xc3419d135191bbca | 96740 | 3.5 | 81.54 | 0.53 | 4 | 14 | 0.29 | True | 1.91 |
| 0x115668f3c694d673:0x73bfd141c6e1669b | 96753 | 4.8 | 1744.91 | 0.71 | 2 | 19 | 0.11 | True | 3.24 |
| 0x11566d436f0c4cc1:0xb0d0dbfba1351beb | 96732 | 4.4 | NaN | NaN | 0 | 69 | 0.00 | False | NaN |
| 0x11566dad4a2c7545:0xed4746f5f86444a2 | 96761 | 4.4 | NaN | NaN | 0 | 25 | 0.00 | False | NaN |

### Univariate EDA
Google ratings are concentrated between 4 and 5 stars: the median is 4.4, and 86% of businesses are rated 4.0 or higher. A long left tail reaches down to 1.2 stars, but fewer than 1% of businesses are rated below 3. With so little spread, there isn't much variation for response behavior to explain.
 
<iframe
  src="assets/rating_hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

On the raw scale, median response delay is extremely right-skewed. It ranges from about 6 minutes to about 29,849 hours (3.4 years), with a median of 61 hours and a mean of 631 hours, so nearly every business lands in the first bar of a raw histogram. I therefore plot the log of delay, where each step is a tenfold change. That matches how delay matters in practice: going from 1 day to 10 days is a big change, while going from 300 to 310 days is not. On this scale the distribution is roughly symmetric. The typical business replies within a few days, and about 46% have a median delay between 10 and 100 hours.

<iframe
  src="assets/log_delay_hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Business replies are overwhelmingly positive. The median business has a mean sentiment of 0.70, the middle 50% fall between 0.51 and 0.83, and only about 1% of responding businesses have a negative average. The left tail probably includes apologetic replies to complaints, since VADER scores words like "sorry" and "unfortunately" as negative.

<iframe
  src="assets/sentiment_hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Bivariate EDA
Businesses that responded to at least one review and those that never did have the same median rating (4.4 stars). The responders' mean is only slightly higher (4.38 vs. 4.31, dashed lines). Simply replying is not linked to a large difference in rating.

<iframe
  src="assets/responded_box.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Among responding businesses, fast and slow responders appear at every rating level, and there is no visible trend between response delay and rating (Spearman's ρ = 0.05). The same is true for response sentiment (ρ = −0.06). Delay and sentiment are also nearly unrelated to each other (ρ = −0.05), so they carry different information. Any association with rating will have to be detected statistically, because it is too small to see in a plot.

 
<iframe
  src="assets/delay_rating_scatter.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Interesting Aggregates
I split businesses into three rating groups (about 19%, 48% and 33% of businesses) and summarized how each group responds:
 
| Rating group | Businesses | Share that responded | Median delay (hours) | Mean reply sentiment |
|:---|---:|---:|---:|---:|
| 4.0 or below | 2,256 | 0.24 | 49.83 | 0.68 |
| 4.1 to 4.5 | 5,600 | 0.27 | 57.82 | 0.64 |
| 4.6 to 5.0 | 3,830 | 0.32 | 70.93 | 0.63 |
 
Higher-rated businesses respond somewhat more often (32% of businesses rated 4.6+ vs. 24% of those rated 4.0 or below). However, they don't respond faster or more warmly: their median delay is *longer* (71 vs. 50 hours), and their replies are slightly *less* positive. This early pattern runs against the intuition that more engaged businesses earn better ratings, and it shows up again in the hypothesis tests.
 
**Mean rating of responders vs. non-responders, by ZIP code.** This pivot table covers the 10 ZIP codes with the most businesses:
 
|   zip_code |   False |   True |
|-----------:|--------:|-------:|
|      96720 |    4.34 |   4.43 |
|      96732 |    4.16 |   4.28 |
|      96740 |    4.33 |   4.41 |
|      96753 |    4.46 |   4.46 |
|      96761 |    4.39 |   4.5  |
|      96797 |    4.23 |   4.32 |
|      96813 |    4.28 |   4.42 |
|      96814 |    4.24 |   4.32 |
|      96815 |    4.18 |   4.24 |
|      96817 |    4.25 |   4.4  |
 
In all 10 ZIP codes, businesses that responded have a higher mean rating than those that never did. The gap ranges from almost nothing (96753) to about 0.15 stars (96813 and 96817). The direction is the same everywhere and only the size changes, which gives a first look at the second half of my research question: whether location changes the relationship.

## Assessment of Missingness
### NMAR Analysis
I believe the review **`text`** column is likely **NMAR**. About 43% of reviews in the data have a star rating but no written text. Whether someone writes text plausibly depends on what that text would have said. A reviewer with a strong opinion, a specific complaint or a story to tell is likely to write it down, while a reviewer with nothing particular to say often leaves only a star rating. In other words, the text is missing *because of* its would-be content: missing reviews are likely shorter and less detailed than the ones we observe, and we cannot check this from the data, since the missing text is exactly what we don't see.

Additional data that could explain this missingness, and make it MAR, includes the **device or app used to post the review** (people posting from a phone are more likely to skip typing), whether the review was submitted through **Google's quick "rate your visit" prompt** (which asks for stars first and makes text optional), and the **reviewer's past habits**, such as the share of their reviews elsewhere that include text.

If we had these columns, the missingness of `text` could be explained by observed information rather than by the missing text itself.

### Missingness Dependency

About 72% of businesses never responded to any review in the data, so their **`response_sentiment`** (and response delay) is missing. My hypothesis test and model only use businesses with these values, so I tested whether this missingness depends on other columns. Missing sentiment is the same as "never responded," so I did not test it against response counts or rates, since that dependence is true by definition.

For each column, I ran a permutation test with 1,000 shuffles and a significance level of 0.05:

- **Null:** the distribution of the column is the same for businesses with and without missing response sentiment.
- **Alternative:** the distributions are different.

I used the Kolmogorov–Smirnov (K–S) statistic for numerical columns because ratings are discrete and skewed, so the two groups could differ in shape rather than only in their means. For ZIP code, a categorical column, I used the total variation distance (TVD).

| Other column | Test statistic | Observed | p-value | Conclusion |
|---|---|---|---|---|
| `avg_rating` | K–S statistic | 0.076 | < 0.001 | Reject: missingness appears to depend on rating |
| `zip_code` | TVD | 0.117 | < 0.001 | Reject: missingness appears to depend on location |
| `pics_share` (share of a business's reviews with photos) | K–S statistic | 0.018 | ≈ 0.37 | Fail to reject: no evidence of dependence |

**Missingness depends on average rating.** Businesses that responded are rated slightly higher than those that never did (mean 4.38 vs. 4.31 stars). The plot below compares the two rating distributions.

<iframe
  src="assets/missingness_rating_dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

None of the 1,000 shuffled K–S statistics were as large as the observed one:

<iframe
  src="assets/missingness_rating_null.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

**Missingness depends on ZIP code.** The observed TVD (0.117) is about twice what random shuffling typically produces (about 0.063), so whether a business responds is associated with where it is located.

**Missingness does not appear to depend on the share of reviews with photos.** The observed K–S statistic is typical of what random shuffling produces, so there is no evidence that how often customers post photos is related to whether a business responds:

<iframe
  src="assets/missingness_pics_null.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This means that the missingness of response sentiment is **not MCAR**. It is associated with rating and location, which is consistent with MAR with respect to those columns. The businesses in my later analyses, the roughly 28% that responded, are therefore not a random sample of all businesses: they are slightly higher-rated and unevenly spread across ZIP codes. My conclusions about response delay and sentiment apply to businesses that respond, not to every Hawaii business. For the same reason, I do not fill missing sentiment or delay with 0, since a business that never responded has no response to measure.

## Hypothesis Testing 
### 1. Is rating associated with response delay or sentiment?
 
- **Null hypothesis:** Among responding businesses, there is no monotonic association between average rating and the predictor (median response delay, or mean response sentiment). Any correlation in the sample is due to random chance.
- **Alternative hypothesis:** Among responding businesses, average rating is monotonically associated with the predictor (in either direction).
- **Test statistic:** Spearman's rank correlation (ρ) between the predictor and average rating.
- **Method:** I shuffled ratings across businesses 5,000 times, recomputed ρ each time, and used a two-sided p-value: the share of shuffled \|ρ\| at least as large as the observed \|ρ\|. I tested each predictor separately.
 
I chose Spearman's ρ because I care about whether higher delay or sentiment tends to go with higher (or lower) ratings, not about a specific straight-line relationship. Spearman's ρ only uses ranks, so it isn't distorted by the extremely skewed delays, and it gives the same result for delay in hours or in log hours. A permutation test does not need assumptions about the shape of either distribution. The test is two-sided because, before looking at the data, a relationship in either direction was plausible.
 
| Predictor | Businesses | Observed ρ | p-value | Conclusion |
|---|---:|---:|---:|---|
| Median response delay | 3,261 | 0.052 | 0.004 | Reject the null |
| Mean response sentiment | 3,302 | −0.063 | 0.0004 | Reject the null |
 
Both p-values are below 0.05, and they stay below 0.05 if I correct for running two tests. So the data suggest that both predictors are associated with rating. However, the associations are **counterintuitive and very weak**. Businesses that take *longer* to reply tend to have slightly *higher* ratings, and businesses whose replies are *more positive* tend to have slightly *lower* ratings. Both correlations are close to 0, so a small p-value here reflects the large sample size rather than a strong relationship, suggesting strong statistical significance but not necessarily practial significance. These results don't mean that replying faster or more warmly changes a business's rating.
 
### 2. Does the association hold within ZIP codes?
 
Location could be a confounder. If some ZIP codes have both higher ratings and slower or less positive replies, that alone could create the overall correlations. To check, I compared businesses only with others in the same ZIP code.
 
- **Null hypothesis:** Within ZIP codes, average rating is not associated with the predictor. Any overall association comes from differences between ZIP codes.
- **Alternative hypothesis:** Within ZIP codes, average rating is monotonically associated with the predictor.
- **Test statistic:** The within-ZIP Spearman's ρ: compute ρ separately in each ZIP code with at least 10 responding businesses, then average them, weighting each ZIP code by its number of businesses.
- **Method:** I shuffled ratings *within* each ZIP code 1,000 times, which keeps every ZIP code's ratings intact but breaks any link with delay or sentiment, and used a two-sided p-value.
 
| Predictor | Businesses (ZIP codes) | Unadjusted ρ | Within-ZIP ρ | p-value |
|---|---:|---:|---:|---:|
| Median response delay | 3,099 (46) | 0.061 | 0.053 | 0.003 |
| Mean response sentiment | 3,139 (46) | −0.064 | −0.050 | 0.008 |
 
<iframe
  src="assets/within_zip_delay_null.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>
 
Both p-values are below 0.05, so I **reject the null hypothesis** for both predictors. The within-ZIP correlations are almost as large as the unadjusted ones, so ZIP code does not appear to explain the associations.
 
### 3. Does the association differ across ZIP codes?
 
- **Null hypothesis:** The association between rating and the predictor is the same in every ZIP code. The ZIP-level correlations differ only by random chance.
- **Alternative hypothesis:** The association between rating and the predictor differs across ZIP codes.
- **Test statistic:** The standard deviation of the ZIP-level Spearman correlations, using the 29 ZIP codes with at least 30 responding businesses. A larger spread means the relationship varies more from place to place.
- **Method:** I randomly reassigned ZIP codes to businesses 1,000 times (keeping each ZIP code's size) and computed the share of simulated standard deviations at least as large as the observed one.
 
| Predictor | Range of ZIP-level ρ | Observed SD | p-value | Conclusion |
|---|---|---:|---:|---|
| Median response delay | −0.314 to 0.315 | 0.144 | 0.091 | Fail to reject |
| Mean response sentiment | −0.246 to 0.237 | 0.131 | 0.218 | Fail to reject |
 
Both p-values are above 0.05, so I **fail to reject the null hypothesis**. The ZIP-level correlations vary about as much as they would if businesses were assigned to ZIP codes at random, so there is no evidence that the relationship between response behavior and rating differs by location. The wide range of ZIP-level correlations mostly reflects how noisy a correlation is when it's based on only a few dozen businesses. Because each ZIP code has relatively few responding businesses, this test can only detect large differences, and smaller differences may still exist.
 
**Conclusion:** Among businesses that respond, Google ratings are statistically associated with response delay and sentiment, but the associations are weak and go in counterintuitive directions. They hold up within ZIP codes, and there is no evidence that they differ by location. 


## Framing a Prediction Problem
My hypothesis tests showed that response delay and sentiment are statistically associated with a business's rating, but only weakly. That leads to a practical question: if you know how a business responds to its reviews, how well can you predict its Google rating?

I will predict a business's average rating from two features: its median response delay and the mean sentiment of its replies. Since the rating is a continuous number between 1 and 5, this is a regression problem. I chose average rating as the target because it is the outcome this whole project centers on, and it is the number customers actually see on Google Maps.

Both features would be known at the time of prediction, because they describe how the business behaves (how fast it replies and what tone it uses), not how customers rated it. Delay and sentiment only exist for businesses that have responded at least once, so the model only covers those businesses, and its results apply to businesses that respond to reviews rather than every business in Hawaii.

I evaluate the model with root mean squared error (RMSE). It is measured in stars, so it's easy to interpret, and it penalizes large mistakes more heavily than mean absolute error does. That matters here because most ratings sit between 4 and 5, so the costly mistakes are badly mispredicting the few low-rated businesses. I hold out 20% of the businesses as a test set and score every model on it, so the baseline and final models can be compared fairly.

## Baseline Model
My baseline model is a **linear regression** that predicts a business's average Google rating (1–5 stars). 

**Features (3 total):**

| Feature | Type | How it's handled |
|---|---|---|
| `response_delay_hours`: the business's median time (in hours) between a review and its reply | Quantitative | Used as-is |
| `response_sentiment`: the average VADER sentiment score of the business's replies (−1 = very negative, +1 = very positive) | Quantitative | Used as-is |
| `zip_code`: the ZIP code from the business's address | Nominal | One-hot encoded |

That's **2 quantitative and 1 nominal** feature. ZIP code has no natural order, so I one-hot encoded it, which gives each ZIP code its own 0/1 column. ZIP codes with fewer than 10 businesses in the training data are combined into one "infrequent" column. That way the model doesn't learn from just a handful of businesses. If a ZIP code shows up in the test data but never appeared in the training data, it gets all zeros.

The model only includes businesses that replied to at least one review (3,261 businesses), because the other two features don't exist for businesses that never respond. I trained it on 80% of these businesses (2,608) and tested it on the other 20% (653), which the model never saw during training.

**Performance on the test set:**

| Model | RMSE | MAE | R² |
|---|---|---|---|
| Always guess the average rating | 0.408 | 0.303 | −0.002 |
| **Baseline model** | **0.402** | **0.295** | **0.029** |

The model is not good because on businesses it has never seen, the model's predictions are off by about 0.40 stars on average. A model that just guesses the average rating for every business is off by 0.41 stars. So knowing a business's response delay, response sentiment and ZIP code improves the guess by less than 0.01 stars. The R² of 0.029 means the model explains only about 3% of the differences in ratings between businesses. Most of that small improvement comes from ZIP code: a model using only response delay and response sentiment does no better than guessing the average (R² = 0.00). The model does about as well on the training data (RMSE = 0.388) as on the test data (RMSE = 0.402), so it isn't memorizing the training businesses. It's simply too weak to predict ratings well.


## Final Model
The final model is still a **linear regression** in a single sklearn `Pipeline`. It uses the same three columns and the **same train/test split** as the baseline, so any difference in performance comes from the model rather than the data. What changes is how the two quantitative columns are turned into features.
 
### Engineered features
 
1. **Log of response delay plus its square: `log(1 + response_delay_hours)` with polynomial features.** Delays range from minutes to more than three years. On the raw scale, a handful of businesses that took months to reply dominate the fitted line, even though the difference between replying in 300 days and 310 days says almost nothing about a business. In terms of how customers experience waiting, what matters is the order of magnitude: an hour, a day, a week or a month. The log puts delays on that scale, where "ten times slower" is the same step everywhere. Adding powers of the log delay lets the model fit a curve instead of a straight line. That makes sense for this data-generating process, since the link between delay and rating may level off or even reverse. For example, very fast replies might come from businesses that monitor complaints closely, while very slow ones might come from owners who rarely check reviews at all.
 
2. **Percentile rank of response sentiment (`QuantileTransformer`).** Almost all replies are positive, and only a few businesses have negative average sentiment, often because VADER reads apologies ("sorry," "unfortunately") as negative. On the raw scale, those few businesses pull the fitted line. Converting each business's sentiment to its percentile rank among training businesses keeps the order (more positive replies still rank higher) but spreads the values out evenly, so the model compares businesses by how warm they are *relative to other businesses* rather than by VADER's raw score. Because this is a nonlinear transformation, it actually changes the model's predictions, unlike standardizing, which would only rescale the coefficients.
 
ZIP code is still one-hot encoded.
 
### Hyperparameter search
 
I tuned two hyperparameters:
 
- **Polynomial degree** for the log delay (1, 2 or 3). Degree 1 is a straight line in log delay; higher degrees allow a curve but can start fitting noise.
- **`min_frequency`** for the ZIP code `OneHotEncoder` (5, 10, 20 or 50). ZIP codes with fewer training businesses than this are grouped together. Lower values keep more location detail but estimate some ZIP codes from very few businesses.
 
I used `GridSearchCV` with 5-fold cross-validation on the training set only, trying all 12 combinations. It picked the combination with the lowest average validation RMSE and then refit that pipeline on the whole training set. The best hyperparameters were **polynomial degree 2** and **`min_frequency` = 10**, with a cross-validated RMSE of 0.393.
 
### Performance
 
| Model | Train RMSE | Test RMSE | Test MAE | Test R² |
|---|---:|---:|---:|---:|
| Baseline | 0.3875 | 0.4016 | 0.2949 | 0.0293 |
| **Final** | **0.3865** | **0.4009** | **0.2941** | **0.0326** |
 
The final model improves on the baseline on every test-set metric: RMSE drops from 0.4016 to 0.4009, MAE from 0.2949 to 0.2941, and R² rises from 0.029 to 0.033. The training and test RMSE are still close, so the extra flexibility didn't lead to overfitting. The improvement is real but small. Predictions are still off by about 0.40 stars on average, which confirms the main finding of this project: how a business responds to reviews, together with where it is located, tells us very little about its Google rating.


## Fairness Analysis
Does my final model predict ratings worse for businesses in Honolulu than for businesses in the rest of Hawaii? Honolulu is the state's dense urban and tourist center, and location is a central part of my research question, so it's worth checking whether the model's errors are larger there.
 
- **Group X: Honolulu.** Test businesses whose ZIP code starts with `968` (208 businesses).
- **Group Y: Rest of Hawaii.** Test businesses whose ZIP code starts with `967`, which covers the rest of Oahu and the neighbor islands (442 businesses). The 3 test businesses without a ZIP code are excluded.
- **Evaluation metric:** RMSE, since this is a regression model (the same metric used to evaluate the baseline and final models).
- **Null hypothesis:** The model is fair. Its RMSE for Honolulu businesses and for businesses in the rest of Hawaii is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its RMSE for Honolulu businesses is different from its RMSE for businesses in the rest of Hawaii.
- **Test statistic:** RMSE(Honolulu) − RMSE(rest of Hawaii). I had no reason beforehand to expect one specific group to be worse, so the test is two-sided: the p-value is the share of simulated differences whose absolute value is at least as large as the observed one.
- **Significance level:** 0.05.
 
To simulate the null, I randomly shuffled the Honolulu / rest-of-Hawaii labels among the test businesses 1,000 times, keeping the final model's predictions fixed, and recomputed the difference in RMSE each time.
 
The final model's RMSE is **0.424** stars for Honolulu businesses and **0.390** stars for businesses in the rest of Hawaii, an observed difference of **0.034** stars. The p-value is **0.476**, well above 0.05, so I **fail to reject the null hypothesis**. Differences this large come up often just from randomly splitting the test businesses into two groups of these sizes, so there is no evidence that the model performs worse for Honolulu businesses than for businesses elsewhere in Hawaii. This doesn't prove the model is perfectly fair, but the data are consistent with it performing similarly in both groups.