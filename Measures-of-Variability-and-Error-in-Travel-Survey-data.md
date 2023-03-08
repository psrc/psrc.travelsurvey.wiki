In every sample, there are variability and error resulting from the sampling process, even in random samples. Our samples are far from random. See [this document](https://www.psrc.org/media/6322). We sample based on characteristics of Census geographies to account for non-response and oversample- observe more samples than is representative of some characteristics, so we can study that characteristic.

To make our estimates match more closely to a representation of the population, we apply weights. These weights can be used to derive statistics such as proportions, totals, medians, and means, in a fairly straightforward manner. In the surveying world, the sampling frame can be translated into strata that have statistical implications.

Calculating standard errors with our survey data has never been entirely clear to us. At one point, we just assumed a simple random sample to calculate errors, because we felt that was better than not providing any measurement of error - at least it points out to the analyst some degree of variability in the data, and to be wary in drawing conclusions from results that are somewhat close to each other. As in the transit mode share went from 3.2% to 3.4% - well that's probably not a measurable change.

PSRC has been using the survey data more to track trends and understand policy impacts, and so measuring true changes is more important now than when the data was only used for long-range modeling. For example, recently we've been trying to understand how residential displacement may have lessened during COVID-19 for people of color, perhaps due to eviction moratoriums. We need to be able to understand which changes are potentially real changes and which changes are just an artifact of sampling and weighting.

Because of the weighting, it seems like there are not closed form solutions to standard error calculations. PUMS uses [replicate weights](https://usa.ipums.org/usa/repwt.shtml) which I think are a way to approximate variation in data resulting from sampling and weighting.

Another further conundrum with measuring standard error, is that many of our metrics are not sampled directly. Trip mode shares are key metric used to measure progress towards transit, walking, and biking. However, our sample comes from households, not trips. Trips are a secondary measurement from people within those households. Trips within households are not independent observations - they are highly correlated with each other. Furthermore, we often sample the same household across many days with the smartphone survey. Our estimates of standard error should account for the interrelated nature of the observations, that they are truly dependent on each other within the household and across days.


Recently, we've been trying to use some R packages to calculate standard error: [survey](https://cran.r-project.org/web/packages/survey/index.html) and [srvyr](https://cran.r-project.org/web/packages/srvyr/index.html). Using these packages, we are able to specify the weights in the sample design. But I do not understand how the survey package is using the weights in the back end. I don't understand how the pieces together- we have variability from regular sampling, variability from non-response, variability because of the weighting process.

When we started using the survey package with weighst, as opposed to using simple closed form solutions for error, the estimates of error were much larger. This seems reasonable based on what I've read but I can't understand just how much more error we should expect. See [for example](https://stats.stackexchange.com/questions/391390/why-does-weighting-increase-the-standard-error-of-an-estimate-of-a-proportion).


The shiny app and psrc.travelsurvey library use the survey and srvyr package methods for estimating errors. You can see an example of the types of error we estimate looking at our [shiny app](https://psrcwa.shinyapps.io/travel-study-stories/) For example select, 2017/2019, Travel, Mode group. It takes a minute for the app to wake up, so please wait. You will see we measured the Transit mode share as 5.2% +/- 0.4%.  If you select the same data for 2021, you will se the transit mode share is 3.2% +/- 0.4%. So in this case, we would most likely draw the conclusion that mode share did go down (we could do a statistical test for significance if we want, but it looks like it did). The result seems most likely reasonable given COVID conditions, not too big of a difference, and not too small.

In this case, how are we accounting for the non-independence of the trip observations across households and times? I don't think we are, so maybe this is still an underestimate of variability?

Or looking at residential displacement, 2017/2019, Reason for leaving previous residence, was the household displaced from its previous location, the proportion estimate is 29.6% +/- 6.5%. 362 displaced, 943 not displaced. The margins of error assume a 90% CI, z= 1.645.
If  you select 2021, Reason for leaving previous residence, was the household displaced from its previous location, the proportion estimate is 26.0% +/- 4.1%.  The total observations were 217 displaced, 545 not displaced.

In this case, we had more households observed in 2017/2019, but a higher measure of error. I'm guessing this has something to do with how the survey package is using the weights to estimate error, but I don't know. I don't know if these estimates are reasonable or not. 

Further, in this case, the error estimate implies that we can't really conclusions from the data as far as if displacement rates changed (again we could test for significance, if wanted).

Examples of how we typically report standard error and related measures can be seen here: [walk and bike data story](https://www.psrc.org/media/7434), [special needs transportation committee presentation](https://www.psrc.org/media/6990)

Some potential ways to move forward:


* Jump into the [survey](https://github.com/cran/survey) and [srvyr](https://github.com/cran/srvyr) code to understand what it doing.

* Try building our own replicate weights and seeing what happens (I think this is easy to operationalize).

* Get more experienced survey statisticians to help us with our questions - who and how?

* Enlist other public agencies working on this problem. 
