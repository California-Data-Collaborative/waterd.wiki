# Number of days

## How to think and talk about the model

Every day there's some chance demand will exceed the max daily supply. We want to be able to make statements like, "there's some low probability X that demand will exceed supply for some large number of minimum days Y". The opposite makes sense as well, though maybe it’s a little less useful: "there's a high probability X that demand will exceed supply for only a small number of minimum days Y." 

In the extreme, we're 100% certain demand will exceed supply for 0 or more days. On the other end, there is only a very, very small chance demand will exceed supply every single day into the future.

50% probability corresponds to the expected value of # days exceeding supply... half the time it will be above that # days, half the time below. 

## Model construction

The toy problem to think about from a statistics textbook perspective is, you're flipping a coin every day in your forecast period. Heads, you've exceeded supply, and tails you haven't. A regular coin is unbiased, so has probability of heads = <img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;p_1" title="p_1" /> = 0.5 for every flip i. Our water demand coin is biased with probability p_i equal to the area under the conditional residual curve from positive infinity down to the maximum supply line, and the probability is different every day and it’s almost never exactly 0.5. I assumed normally distributed model errors here, so this was a simple Z-table look-up. Very fast to compute in-app, in real-time. (With a lot more work, it’s possible to relax this normality assumption.)

Here’s an illustration of computing p_i for a single day i. The point prediction is equal to mu (μ), which is the mean of the normal distribution. <img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;X_1" title="X_1" /> is the daily maximum RW + storage supply. The area under the curve from X_1 and up is equal to the probability that demand will exceed supply for that day. This is how to compute <img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;p_1" title="p_1" />.

![one tailed z score](https://github.com/fwhigh/waterd/blob/master/math_picture/fig-ch06_04_01n.jpg)

Then this has to be done across many days i. If <img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;p_1" title="p_1" /> were the same every day, then we could use a Binomial distribution as-is to compute # days demand exceeds supply at any confidence limit. Again, in our context p_i is different for every day i. Solving this in full generality is totally possible numerically, but clunky as far as I can tell:

http://stats.stackexchange.com/questions/9510/probability-distribution-for-different-probabilities 

For many trials (days) and a couple other assumptions, you can apply the Central Limit Theorem and approximate the # days demand exceeds supply as a normal distribution with a particular mean and variance. This approximation is very clean and highly amenable to in-app computations.

The full numerical solution could be done in-app as well, but this likely requires that we generate numerical look-up tables offline. This would be an additional time investment for what I'm guessing would be only a small marginal gain in accuracy. Certainly not worth solving right now as we're just building this out, but this can be prioritized down the line. 

## Summary of model and assumptions

For N Bernoulli trials with different success probabilities <img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;p_1" title="p_1" />, for N large and <img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;p_1" title="p_1" /> never too small, the distribution of n successes is normal with mean 

<img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;\mu=\sum&space;p_1" title="\mu = \sum p_1" /> 

and variance 

<img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;\sigma^2=\sum&space;p_1(1-p_1)" title="\sigma^2=\sum p_1(1-p_1)" />.

Translating this to the demand and supply forecasting problem:
* Trial i = day
* N = number of days from now to the end of the forecast period
* n = number of days demand exceeds supply from now to the end of the forecast period
* p_i = chance of exceeding the max daily supply

Here’s the daily chance of exceeding supply:

<img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;p_i&space;=&space;P(X&space;\geq&space;x_1)&space;=&space;\int_{x_1}^{\infty}&space;P(X)&space;dX" title="p_i = P(X \geq x_1) = \int_{x_1}^{\infty} P(X) dX" />

<img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;x_1" title="x_1" /> is the max daily supply. Here’s the distribution of n.

<img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;n&space;\sim&space;Normal\left(\sum_{i=1}^N&space;p_i,\sum_{i=1}^N&space;p_i(1-p_i)\right)" title="n \sim Normal\left(\sum_{i=1}^N p_i,\sum_{i=1}^N p_i(1-p_i)\right)" />

Assumptions made, and ideas on how to make more exact:
* Model errors in daily forecast values are normally distributed. Can be relaxed by finding another, more accurate distribution, if one exists.
* Model errors are uncorrelated across days. Can be relaxed by using a covariance matrix when applying the Central Limit Theorem.
* <img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;p_1" title="p_1" /> is never too small. 
* N is large enough to apply central limit theorem. 
Building lookup tables via Monte Carlo is a way to relax most or all of these assumptions. Table construction would happen offline, and data products would be derived from lookups in the app for low latency computations. 

# Million gallons

It’s also possible to estimate mg above the max supply line using the same set of assumptions. 

This model diverges from the # days model insofar as we’re interested not just in binary outcomes per day, but also in the expected value of excess demand using probability distribution of million gallons (a continuous variable) above the maximum supply.  

Consider just one day’s worth of forecasting. The probability of exceeding supply is already solved above. Now I’m also interested in the expected value of excess demand in million gallons.

<img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;d_i&space;=&space;E_{X\geq&space;x_1}(X)-x_1&space;=&space;\frac{\int_{x_1}^\infty&space;X&space;P(X)&space;dX}{\int_{x_1}^\infty&space;P(X)dX-x_1}&space;=\frac{1}{p_i}\int_{x_1}^\infty&space;X&space;P(X)&space;dX-x_1" title="d_i = E_{X\geq x_1}(X)-x_1 = \frac{\int_{x_1}^\infty X P(X) dX}{\int_{x_1}^\infty P(X)dX-x_1} =\frac{1}{p_i}\int_{x_1}^\infty X P(X) dX-x_1" />

This differs from the probability of exceeding max supply x1 in the introduction of the multiplier X in the integrand, and in the subtraction of maximum supply. This is the expected value over the error function, which doesn’t have a closed form solution far as I know, so I have to do numerical integration (aka quadrature) in the app. Care has to be taken to normalize by the area under the curve, which is just equal to pi. 

Computing this is reasonably fast for 15 day forecasts, but gets a bit slow for multiple years’ worth of forecasts.

Here’s the distribution of total excess demand D in million gallons across multiple days.

<img src="https://latex.codecogs.com/png.latex?\fn_jvn&space;D\sim&space;Normal\left(\sum_{i=1}^N&space;p_i&space;d_i,\sum_{i=1}^N&space;p_i(1-p_i)d_i^2\right)" title="D\sim Normal\left(\sum_{i=1}^N p_i d_i,\sum_{i=1}^N p_i(1-p_i)d_i^2\right)" />
