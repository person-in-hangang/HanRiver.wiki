**reference** https://github.com/valencebond/Strong_Baseline_of_Pedestrian_Attribute_Recognition13

## PAR - Pedestrian Attribute Recognition

<img src="https://user-images.githubusercontent.com/63892932/120917739-d0f0fa80-c6eb-11eb-8596-757eac133bc3.png" width="800">

Pedestrian attribute recognition is to predict multiple attributes of pedestrian images as semantic descriptions in video surveillance, such as age, gender and clothing.

## Dataset Info

<img src="https://user-images.githubusercontent.com/63892932/120918562-013a9800-c6f0-11eb-95c8-b80cebea07ac.png" width="800">


PA100K[[Paper](https://openaccess.thecvf.com/content_ICCV_2017/papers/Liu_HydraPlus-Net_Attentive_Deep_ICCV_2017_paper.pdf)][[Github](https://github.com/xh-liu/HydraPlus-Net)]


PA-100K is a recent-proposed large pedestrian attribute dataset, with 100,000 images in total collected from outdoor surveillance cameras. It is split into 80,000 images for the training set, and 10,000 for the validation set and 10,000 for the test set. This dataset is labeled by 26 binary attributes. The common features existing in both selected dataset is that the images are blurry due to the relatively low resolution and the positive ratio of each binary attribute is low.



You just download annotation file.
~~~
./dataset/pa100k/annotation.mat
~~~

## Pretrained Models

Pretrained models are provided now at [Google Drive](https://drive.google.com/drive/folders/1t2SG7-jAalF8gx3uvApA6hUzVh_lR-y0).

~~~
./dataset/pa100k_ckpt_max.pth
~~~

## How it's implemented?
<img src="https://user-images.githubusercontent.com/63892932/120917453-625f6d00-c6ea-11eb-95b3-ebab62fc82a5.png" width="300">
<img src="https://user-images.githubusercontent.com/63892932/120917467-74d9a680-c6ea-11eb-80d7-b4808e52a0c4.png" width="300">

### 1.

