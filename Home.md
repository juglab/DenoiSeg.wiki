
![](https://github.com/juglab/DenoiSeg/blob/future-gh-pages/resources/images/Teaser_1.png)  

1. [What is DenoiSeg?](#Header1)  
2. [How to use DenoiSeg?](#Header2)  
3. [Qualitative Results](#Header3)  
4. [Quantitative Performance Comparisons](#Header4)  
5. [Contact us](#Header5)  

### What is DenoiSeg?

DenoiSeg is a deep learning based segmentation method which can leverage unsupervised denoising with Noise2Void for cell/nuclei segmentation using only limited amount of ground truth segmentation annotations. The key contribution is to train a network for performing denoising and segmentation jointly. The reason for the success of DenoiSeg is that segmentation can profit from denoising, especially when performed jointly within the same network. The network becomes a denoising expert by seeing all available raw data, while co-learning to segment, even if only a few segmentation labels are available. We believe that DenoiSeg offers a viable way to circumvent the tremendous hunger for high quality training data and effectively enables few-shot learning of dense segmentations. For meow details, please see the [paper](https://arxiv.org/abs/2005.02987).

### How to use DenoiSeg?

DenoiSeg is available as a pip installable package. Just follow these simple steps [here](https://github.com/juglab/DenoiSeg/tree/refactoring_mouse) to get DenoiSeg running on your machine. We also provide example Jupyter notebooks to try DenoiSeg for some publicly available datasets from our publication. 












