# Hawaii Business Analytics Customer Engagement and Rating Prediction
Zhuolin Kuang (z5kuang@ucsd.edu)

## Introduction
This project is an observational data analysis of Google Maps reviews and business information for locations in Hawaii. A business response is one visible form of customer engagement. How frequent they respond, how quickly they resopnd, and the tone of their replies may vary with the kind of business and may be associated with their overall ratings. Understanding these patterns can describe how engagement and public review outcomes move together and determine whether active customer engagement measurably improves business performance. Therefore, in this project, I will examine data from Google Local dataset, which contains reviews and business metadata collected through September 2021 in Hawaii and explore the relationship between business response behaviors (response time and response sentiment) and customer ratings.

With this motivation, my central research question for this project will be: **Across Hawaii businesses, are the Google-listed customer average ratings of a business associated with its response delay, and response sentiment? If so, do these associations vary by location of business (ZIP code)?**

Response delay will be determined by the median difference between the response timestamp and review timestamp, calculated only for valid responses with nonnegative delay. Response sentiment will be measured with the VADER sentiment score for the response text, and averaged by business. Additionally, I will extract the five-digit ZIP code from each business’s address when available. However, ZIP code may not capture every meaningful difference between locations because some ZIP codes may have too few businesses for reliable comparisons. 

## Data Cleaning and EDA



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

This means that the missingness of response sentiment is **not MCAR**. It is associated with rating and location, which is consistent with MAR with respect to those columns. (These tests can only detect dependence on observed columns; they cannot rule out that the missingness also depends on unobserved factors.) The businesses in my later analyses, the roughly 28% that responded, are therefore not a random sample of all businesses: they are slightly higher-rated and unevenly spread across ZIP codes. My conclusions about response delay and sentiment apply to businesses that respond, not to every Hawaii business. For the same reason, I do not fill missing sentiment or delay with 0, since a business that never responded has no response to measure.





## Hypothesis Testing








## Prediction Problem
My hypothesis tests showed that response delay and sentiment are statistically associated with a business's rating, but only weakly. That leads to a practical question: if you know how a business responds to its reviews, how well can you predict its Google rating?

I will predict a business's average rating from two features: its median response delay and the mean sentiment of its replies. Since the rating is a continuous number between 1 and 5, this is a regression problem. I chose average rating as the target because it is the outcome this whole project centers on, and it is the number customers actually see on Google Maps.

Both features would be known at the time of prediction, because they describe how the business behaves (how fast it replies and what tone it uses), not how customers rated it. I left out individual review ratings and review text, since the average rating is essentially computed from those reviews and using them would give the model the answer. Delay and sentiment only exist for businesses that have responded at least once, so the model only covers those businesses, and its results apply to businesses that respond to reviews rather than every business in Hawaii.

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




## Fairness Analysis