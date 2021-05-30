## PoseNet

<img src="https://user-images.githubusercontent.com/32676310/120095271-0c298180-c160-11eb-8499-08cb3cb6cf18.png" width="900">

The PoseNet estimates the `root-relative 3D pose` from a cropped human image.

`The first part` is the **backbone**, which extracts a useful global feature from the cropped human image using ResNet. 

`The second`, the pose estimation part takes a feature map from the backbone part and **upsamples** it using three consecutive deconvolutional layers with **batch normalization layers** and **ReLU** activation function

A 1-by-1 convolution is applied to the **upsampled** feature map to produce the **3D heatmaps for each joint**.

reference : [ Camera Distance-aware Top-down Approach for 3D Multi-person Pose Estimation from a Single RGB Image (ICCV 2019)](https://arxiv.org/abs/1907.11346)


***

## Performance
![](https://user-images.githubusercontent.com/32676310/120095445-f6688c00-c160-11eb-98cd-2349471a3a69.JPG)

* Sequence-wise comparison with state-of-the-art methods on the MuPoTS-3D dataset

![](https://user-images.githubusercontent.com/32676310/120095505-54956f00-c161-11eb-8442-63a2c303f357.JPG)

*  Joint-wise comparison with stateof-the-art methods on the MuPoTS-3D dataset. All groundtruths are used for evaluation.

* Pre-trained model of RootNet in [here](https://drive.google.com/drive/folders/1V7fuKtzNovLte2jSF2fw0gyBiEZQFQ_k)
* Bounding boxs (from DetectNet and **not extended**) of Human3.6M and MuPoTS-3D datasets in [here](https://drive.google.com/drive/folders/1oBluPpX1YV5YLOU7qytbvdUkn0tp_Yyk). **You can use this to test RootNet**.
* Bounding boxs (from DetectNet and **extended**) and root joint coordinates (from RootNet) of Human3.6M, MSCOCO, and MuPoTS-3D datasets in [here](https://drive.google.com/drive/folders/1oPugnYuxPnVSKtxpGQuzJKimhq7PtX_M). **You should not use the bounding boxs of this file to test RootNet because the boxs are extended. Please use the right above one (bounding boxs from DetectNet without bbox extension)**.
* Bounding boxs (GT) and root joint coordinates (from RootNet) of 3DPW dataset (only test set) in [here](https://drive.google.com/drive/folders/1kUpw2m4Xcq1NFjSzDqGgKTW19Rd5jHx4). The result is obtained from RootNet trained on MuCo+MSCOCO (without 3DPW training set).

reference : [https://github.com/mks0601/3DMPPE_POSENET_RELEASE](https://github.com/mks0601/3DMPPE_POSENET_RELEASE)

