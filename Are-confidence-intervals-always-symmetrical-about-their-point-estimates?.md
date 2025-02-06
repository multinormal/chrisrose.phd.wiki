Confidence intervals are used to express the degree to which the play of chance could have influenced an estimate of some parameter (e.g., a treatment effect). Many people are taught, or develop the intuition, that confidence intervals are symmetrical about their point estimates (in other words, that the point estimate is always halfway between the lower and upper limit of its confidence interval). This is not correct.

It's worth stating the only property that a 95% confidence interval is required to have: **a 95% confidence interval is an interval obtained from a procedure that, if repeated 100 times, is _expected_ to produce 95 intervals that contain the true value of a parameter of interest, and 5 that do not**. Note that this does not require a confidence interval to be symmetrical about its point estimate.

> [!NOTE]
> A common minunderstanding is that the true value of a parameter has some probability of being within a particular confidence interval.
> This is not correct. A confidence interval either contains or does not contain the true value.

> [!NOTE]
> Some people misinterpret confidence intervals as having the property that values of the parameter near the ends of the 
> interval are less "likely" than values close to the point estimate. This interpretation can be true in some sense for confidence
> intervals computed using certain methods. However, confidence intervals are not required to have this property, so it is probably
> sensible to avoid this way of thinking about confidence intervals unless you are being mathematically precise in how
> you apply this interpretation, and to which kinds of confidence intervals.

## A common example of an asymmetrical confidence interval

Effect measures that are ratios (e.g., odds ratio, risk ratio, rate ratio, hazard ratio) are typically estimated on a log scale (e.g., the log risk scale). Two-sided Wald-type confidence intervals (see below) for such effect measures are typically computed on the log scale. A two-sided Wald-type confidence interval that is computed on the “original scale” (here, the log scale), is guaranteed to be symmetrical about the point estimate (see below).

It can be easier to interpret ratios rather than log ratios, so the point estimate and the Wald-type confidence interval limits are typically transformed from the log scale to the ratio scale via exponentiation. The exponential function is nonlinear, and this nonlinearity induces some degree of asymmetry in the confidence interval about the point estimate on the ratio scale.

> [!NOTE]
> This is not the only way to obtain a confidence interval for a ratio after having estimated a parameter on the log scale.
> Another approach is to transform the standard error that is estimated on the log scale to the ratio scale (e.g., using the
> delta method), and then use the transformed standard error to compute a Wald-type confidence interval on the ratio scale. This
> **will** give a symmetrical confidence interval on the ratio scale. 

## What is a Wald-type confidence interval?

If you have been taught how to compute a 95% confidence interval, you probably already know the answer to this question. A two-sided Wald-type confidence interval is computed as $\hat{x} ± 1.96 \times \mathrm{SE}$, where $\hat{x}$ is the point estimate, $\mathrm{SE}$ is the standard error of the estimate, and 1.96 is a critical value ("magic number") for the normal distribution that ensures that the 95% confidence interval has the desired 95% coverage.

> [!NOTE]
> Many people misinterpret the expression for a Wald-type confidence interval and the normal assumption behind it to mean that the true 
> value of the parameter must be normally distributed around $\hat{x}$. This is not correct. The true value of the parameter is fixed, and 
> does not follow any distribution. It is the confidence interval that follows some distribution: each time you repeat a study, the 
> confidence interval you will compute will be different due to the play of chance. 

Two-sided Wald-type confidence intervals are guaranteed to be symmetrical because of the ± in the expression above: the confidence interval extends the same distance below and above the point estimate. However, this symmetry is lost if we transform the confidence interval to another scale using a nonlinear function, as is common when estimating ratios.

You will see criticism of the Wald-type confidence interval for estimating proportions. There are lots of ways to compute confidence intervals, but it can be especially important to use alternative methods when estimating a proportion.

## Are there other ways to compute confidence intervals?

Yes. Wald-type confidence intervals are widely used because they are trivial to compute. This made them popular (and in most cases perhaps the only option) before computers could routinely be used for statistical work. Computers can calculate Wald-type confidence intervals very quickly, so Wald-type confidence intervals are still the most commonly-reported type of confidence interval.

Wald-type confidence intervals are not perfect. They are based on a normal approximation (recall the magic 1.96 above), and in some cases this may result in confidence intervals that do not have the desired coverage probabilities.

Depending on the situation, Wald-type confidence intervals can be too narrow (e.g., a 95% interval might only have 90% coverage) or too wide (e.g., a 95% interval might have 98% coverage). Depending on the application, sub- or super-nominal coverage may be helpful or harmful.

Many methods for computing confidence intervals exist. Among these are bootstrapping and profile likelihood.

### Bootstrapping

Unlike the Wald-type confidence interval, bootstrapping does not rely on a normal assumption (or any parametric assumption, although there are variants that make various distributional assumptions).

A confidence interval is bootstrapped by computing the point estimate of your parameter of interest for each of many resamplings of your data. Resampling is a procedure that mimics running your entire study again (e.g., in a randomized trial the procedure mimics recruiting a new set of participants and randomizing them to the trial arms). Resampling can be performed by making a new data set with the same number of observations as in your original data, but where each observation is an observation chosen randomly from the original data set. You then estimate your parameter of interest using each resampled data set. This gives one point estimate of the parameter for each resampling. Finally, you use some procedure that uses these point estimates to compute a confidence interval.

There are many ways of doing the various steps described above, but in general there is no guarantee that bootstrapped confidence intervals are symmetric.

You may be sceptical of the method because it appears to reuse the same data and get "something for free". However, if it is possible to use one data set to compute a confidence interval using Wald's procedure , why should it be impossible to use one data set to compute a confidence interval using a different procedure?

Bootstrapping is attractive when you cannot rely on the normal assumption used by the Wald-type confidence interval, and deriving an analytical expression for the confidence interval you need is difficult or impossible. The disadvantage of the method is that it can require a lot of computation. Computers are now very fast, which does mitigate this disadvantage, but bootstrapping can still slow down analysis work.

> [!NOTE]
> Bootstrapping relies on resampling, in which each resampled data set contains observations selected randomly from the original data.
> If the bootstrapping procedure is performed more than once using different resamplings, a different confidence interval will be computed.
> This is obviously undesirable, so it is important to prespecify how the resampling will be done to ensure that you cannot simply choose a resampling that gives you a convenient result. The following method, profile likelihood, does not have this problem.

### Profile likelihood

Parameters are often estimated using a procedure called maximum likelihood. Maximum likelihood estimates a parameter of interest by finding the value of the parameter that maximizes a likelihood function. The likelihood function is computed from your data and a candidate value of your parameter, and measures how likely it would be for the candidate value to have generated your data. The shape of the likelihood function around its maximum can be used to construct a confidence interval:

* If the likelihood function is very flat around its maximum, then this suggests that there is a wide range of values of the parameter that are almost as likely to have generated the data as the maximum likelihood estimate. In other words, the parameter has not been estimated very precisely. In this scenario the confidence interval would be wide.

* If the likelihood function decreases quickly as the candidate value is changed from the maximum likelihood estimate, then this suggests that the maximum likelihood estimate of the parameter is very likely to have generated the data, while other values are much less likely to have done so. In other words, the parameter has been estimated very precisely. In this scenario the confidence interval would be narrow.

The Wald-type confidence interval approximates the shape of the likelihood function around its maximum using a normal distribution. However, it is possible to study ("profile") the actual shape of the function around its maximum, and use this to construct a confidence interval without using the normal approximation. Such a confidence interval is not guaranteed to be symmetrical because the likelihood function is not guaranteed to be symmetrical.

Like bootstrapping, profile likelihood is attractive when you cannot rely on the normal assumption used by the Wald-type confidence interval, particularly in the case of small data sets. Profile likelihood is less flexible than the bootstapping method because it requires you to use maximum likelihood estimation (though in practice this is often the case); bootstrapping can be used with any estimation method. Profile likelihood is generally less well supported in statistical software than bootstrapping.

> [!NOTE]
> In more complex scenarios, a likelihood function can have more than one maximum. You can imagine that this can make it more challenging
> to construct a confidence interval (e.g., perhaps we would want to construct multiple intervals, one for each maximum), as well as 
> to interpret such a result.