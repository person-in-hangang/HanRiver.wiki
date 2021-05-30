## RootNet

![](https://user-images.githubusercontent.com/32676310/120094804-7db40080-c15d-11eb-8cf9-5a1ec8b6d648.JPG)

The RootNet estimates the `camera-centered coordinates` of the human root, R = (xR, yR, ZR) from a `cropped human image`.

The estimated 2D image coordinates are `back-projected` to the `camera-centered coordinate` space using the estimated `depth value`, which becomes the final output.

reference : [https://arxiv.org/abs/1907.11346](https://arxiv.org/abs/1907.11346)


***

### Performance
<img src="https://user-images.githubusercontent.com/32676310/120094971-42fe9800-c15e-11eb-9f5f-ffc812f56b0f.JPG" width="500">

* Pre-trained model of RootNet in [here](https://drive.google.com/drive/folders/1V7fuKtzNovLte2jSF2fw0gyBiEZQFQ_k)
* Bounding boxs (from DetectNet and **not extended**) of Human3.6M and MuPoTS-3D datasets in [here](https://drive.google.com/drive/folders/1oBluPpX1YV5YLOU7qytbvdUkn0tp_Yyk). **You can use this to test RootNet**.
* Bounding boxs (from DetectNet and **extended**) and root joint coordinates (from RootNet) of Human3.6M, MSCOCO, and MuPoTS-3D datasets in [here](https://drive.google.com/drive/folders/1oPugnYuxPnVSKtxpGQuzJKimhq7PtX_M). **You should not use the bounding boxs of this file to test RootNet because the boxs are extended. Please use the right above one (bounding boxs from DetectNet without bbox extension)**.
* Bounding boxs (GT) and root joint coordinates (from RootNet) of 3DPW dataset (only test set) in [here](https://drive.google.com/drive/folders/1kUpw2m4Xcq1NFjSzDqGgKTW19Rd5jHx4). The result is obtained from RootNet trained on MuCo+MSCOCO (without 3DPW training set).

reference : [https://github.com/mks0601/3DMPPE_ROOTNET_RELEASE](https://github.com/mks0601/3DMPPE_ROOTNET_RELEASE)