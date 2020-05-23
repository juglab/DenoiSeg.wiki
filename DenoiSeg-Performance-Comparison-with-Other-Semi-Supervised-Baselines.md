Upon reviewers' request, we have performed additional performance comparisons with state-of-the-art semi-supervised methods, namely Finetune and Finetune Sequential schemes which were [reported](https://arxiv.org/pdf/1911.12239.pdf) to outperform U-Net and the sequential schemes mentioned in our manuscript (The baseline and sequential schemes in the graphs below are the same as reported in our manuscript). Our results show that we outperform these semi-supervised baselines as well by a large margin in terms of both Average Precision (AP) and SEG scores for various noise levels, especially when only limited ground truth labels are used for training the segmentation task. For many more qualitative and quantitative results, please refer to the results section [here](https://github.com/juglab/DenoiSeg/wiki).

**AP (left) and SEG (right) scores for DSB data corrupted with gaussian noise of zero mean and standard deviation 20**

![DSBn20](https://user-images.githubusercontent.com/31291854/82742568-5d8a7e00-9d60-11ea-9290-1d90d276a047.png)

**AP (left) and SEG (right) scores for DSB data corrupted with gaussian noise of zero mean and standard deviation 10**

![DSBn10](https://user-images.githubusercontent.com/31291854/82742566-57949d00-9d60-11ea-93d9-8ae924c06378.png)

Figure: On the x-axis, we show the number of ground truth segmentation images available for training any particular scheme. Our DenoiSeg method with default alpha = 0.5 as well as our DenoiSeg scheme with best alpha outperform all other baselines for low number of annotations. Please refer to our [paper](https://arxiv.org/pdf/2005.02987.pdf) to find out details on how the best alpha is computed. 


