## **Introduction**

Server consists of official [PyTorch](https://pytorch.org/) implementation of **1)** [Camera Distance-aware Top-down Approach for 3D Multi-person Pose Estimation from a Single RGB Image (ICCV 2019)](https://arxiv.org/abs/1907.11346) and **2)** [Pedestrain Attribute Recognition](https://github.com/valencebond/Strong_Baseline_of_Pedestrian_Attribute_Recognition13). 

* **Camera Distance-aware Top-down Approach for 3D Multi-person Pose Estimation from a Single RGB Image (ICCV 2019)** contains [RootNet](https://github.com/mks0601/3DMPPE_ROOTNET_RELEASE) part and [PoseNet](https://github.com/mks0601/3DMPPE_POSENET_RELEASE) part.

* **RootNet & PoseNet** : These are used to estimate person's height & fallen detection
* **Pedestrain Attribute Recognition(PAR)** : This is used to estimate person's three most probable features

## Dependencies
* [PyTorch](https://pytorch.org/)
* [CUDA](https://developer.nvidia.com/cuda-downloads)
* [cuDNN](https://developer.nvidia.com/cudnn)
* [Anaconda](https://www.anaconda.com/products/individual)
* [COCO API](https://github.com/cocodataset/cocoapi)

`Python 3.6 version with PyCharm is used for development`

## Start Guide

```
1. Install Python and Python development environment (ex. PyCharm) on your computer
```

```
2. Go to demo folder
```

```
3. Run mysocket.py
