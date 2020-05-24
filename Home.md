
![](https://github.com/juglab/DenoiSeg/blob/future-gh-pages/resources/images/Teaser_1.png)  

1. [What is DenoiSeg?](#header1)
2. [How to use DenoiSeg?](#header2)  
3. [Qualitative Results](#header3)  
4. [Quantitative Performance Comparisons](#header4)  
5. [Contact us](#header5)  


<a name="header1"/>


## What is DenoiSeg?

DenoiSeg is a deep learning based segmentation method which can leverage unsupervised denoising with Noise2Void for cell/nuclei segmentation using only limited amount of ground truth segmentation annotations. The key contribution is to train a network for performing denoising and segmentation jointly. The reason for the success of DenoiSeg is that segmentation can profit from denoising, especially when performed jointly within the same network. The network becomes a denoising expert by seeing all available raw data, while co-learning to segment, even if only a few segmentation labels are available. We believe that DenoiSeg offers a viable way to circumvent the tremendous hunger for high quality training data and effectively enables few-shot learning of dense segmentations. For more details, please see the [paper](https://arxiv.org/abs/2005.02987).

<a name="header2"/>


## How to use DenoiSeg?

DenoiSeg is available as a pip installable package. Just follow these simple steps [here](https://github.com/juglab/DenoiSeg/tree/refactoring_mouse) to get DenoiSeg running on your machine. We also provide example Jupyter notebooks to try DenoiSeg for some publicly available datasets from our publication. 

<a name="header3"/>


## Qualitative Results

We show results on three diverse datasets: DSB 2018, a developing Fly Wing and a Mouse Nuclei dataset. For each dataset, we add Gaussian noise with mean 0 and standard deviation 10 and 20. The dataset names are accordingly extended by n0, n10 and n20 to indicate the amount of additional noise. We compare against two baselines: (i) DenoiSeg trained purely for segmentation (referred to as Baseline), and a sequential scheme based on [Prakash et. al](https://arxiv.org/pdf/1911.12239.pdf) that first trains a denoiser and then the aforementioned baseline (referred to as Sequential).

<b>DenoiSeg results using only only 10, 2 and 2 ground truth segmentation annotations for DSB, Fly Wing and Mouse Nuclei dataset respectively:</b>
1. [Results for noise level n20](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n20-very-low-amount-of-GT-annotations) 

2. [Results for noise level n10](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n10-very-low-amount-of-GT-annotations) 

3. [Results for noise level n0](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n0-very-low-amount-of-GT-annotations)
 
<b>DenoiSeg results using only only 38, 7 and 5 ground truth segmentation annotations for DSB, Fly Wing and Mouse Nuclei dataset respectively:</b>

1. [Results for noise level n20](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n20-moderate-amount-of-GT-annotations) 

2. [Results for noise level n10](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n10-moderate-amount-of-GT-annotations) 

3. [Results for noise level n0](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n0-moderate-amount-of-GT-annotations)


<b>DenoiSeg results using only only 304, 29 and 18 ground truth segmentation annotations for DSB, Fly Wing and Mouse Nuclei dataset respectively:</b>

1. [Results for noise level n20](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n20-sufficient-amount-of-GT-annotations) 

2. [Results for noise level n10](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n10-sufficient-amount-of-GT-annotations) 

3. [Results for noise level n0](https://github.com/juglab/DenoiSeg/wiki/Qualitative-segmentation-results-n0-sufficient-amount-of-GT-annotations)



<a name="header4"/>


## Quantitative Performance Comparisons

We compare the results of DenoiSeg with the above mentioned baselines in terms of <a href="http://host.robots.ox.ac.uk/pascal/VOC/pubs/everingham10.pdf"> AP</a> score and <a href="https://www.nature.com/articles/nmeth.4473"> SEG</a> score. For each dataset and each noise level, the tables present DenoiSeg setups with different values of hyperparameter `Alpha`. Additionally we also compare to results that use (the a priori unknown) best `Alpha`. Please refer to the [paper](https://arxiv.org/abs/2005.02987) to see how the best `Alpha` is found. The figures corresponding to the tables below can be found in the <a href="https://arxiv.org/abs/2005.02987">  paper</a>.

[**Result tables of DSB dataset**](https://github.com/juglab/DenoiSeg/wiki/Quantitative-segmentation-comparison-for-DSB-dataset).

[**Result tables of Flywing dataset**](https://github.com/juglab/DenoiSeg/wiki/Quantitative-segmentation-comparison-for-Flywing-dataset).

[**Result tables of Mouse dataset**](https://github.com/juglab/DenoiSeg/wiki/Quantitative-segmentation-comparison-for-Mouse-dataset).

[**Additive Gaussian Noise Augmentation**](https://github.com/juglab/DenoiSeg/wiki/Gaussian-Noise-Augmentation).

[**Performance Comparison with Other Semi-Supervised Segmentation Routines**](https://github.com/juglab/DenoiSeg/wiki/DenoiSeg-Performance-Comparison-with-Other-Semi-Supervised-Baselines)


<a name="header5"/>


## Contact us

If you have questions about our methods or have issues with our code, please open an issue and we will get back to you as soon as possible. Enjoy segmenting and denoising your data with DenoiSeg! 




