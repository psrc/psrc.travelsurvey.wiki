In every sample, there are variation even if the sample is random.

Our samples are far from random. We sample based on characteristics of Census geographies to account for non-response and oversample- observe more samples than is representative of some characteristics, so we can study that characteristic.

To make our data be a closer representation of the population, we apply weights. These weights can be used to derive statistics such as proportions, totals, medians, and means, in a fairly straightforward manner.

Calculating standard errors has never been entirely clear to us. At one point, we just assumed a simple random sample to calculate errors, because we felt that was better than not providing any measurement of error - at least it points out to the analyst some degree of variability in the data, and to be wary in drawing conclusions from results that are somewhat close to each other. As in the transit mode share went from 3.2% to 3.4% - well that's probably not a measurable change.

Because of the weighting, it seems like there are not closed form solutions to standard error calculations. PUMS uses replicate weights which I think are a way to approximate variation in data resulting from sampling and weighting.



