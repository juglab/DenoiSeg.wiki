# Additive Gaussian Noise Augmentation
Upon request we investigated if additive Gaussian Noise as form of data augmentation could yield any benefits for our baseline.

During training each patch is augmented with a new random sample of additive Gaussian Noise with zero-mean and standard deviation of 0.2. The same noise is applied to the validation data. During testing we look at both options (i) with noise augmentation during testing (train & test) and (ii) without noise augmentation during testing (train only).

| Method                                         | Average Precision |
|:-----------------------------------------------|------------------:|
| Baseline                                       |     0.578 +/-0.01 |
| Baseline with Noise Augmentation (train & test)|             0.566 |
| Baseline with Noise Augmentation (train only)  |             0.597 |
| DenoiSeg                                       |    0.625 +/-0.008 |
| DenoiSeg with Noise Augmentation (train & test)|             0.674 |
| DenoiSeg with Noise Augmentation (train only)  |             0.607 |

Since the baseline and DenoiSeg are run five times we additionally report one standard error about the mean. For the noise augmentation experiments only a single run is currently available.

With this small set of experiments we can conclude that noise augmentation has a beneficial effect for the baseline and DenoiSeg, with the effect being more pronounced for DenoiSeg. While this observation is enlightening, adding another hyper parameter to the experimental setup would increase the number of experiments manifold. 