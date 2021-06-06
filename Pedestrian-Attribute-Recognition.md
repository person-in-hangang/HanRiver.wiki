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

**1. Using bounding box information in the picture, only people are cut off.**

~~~
    x_min, y_min, width, height = int(temp[1]), int(temp[2]), int(temp[3]), int(temp[4])
    # received bbox
    bbox_split = [[x_min, y_min, width, height]]
    image = bytes(image)
    encoded_img = np.fromstring(image, dtype=np.byte)
    img = cv2.imdecode(encoded_img, cv2.IMREAD_COLOR)
    img_trim = img[y_min:y_min + height, x_min:x_min + width]
~~~

**2. Load pretrained model, label list**

~~~
def get_reload_weight(model_path, model):
    checkpoint = torch.load(model_path)
    model.load_state_dict(checkpoint['state_dicts'])
    return model



def get_labels(dataset='PA100k'):
    if dataset is 'PA100k':
        mat = scipy.io.loadmat('./annotation.mat')
        list = []

        for i in mat['attributes']:
            list.append(i[0][0])
        return list
~~~

**3. Predict attribute from trimed images**

~~~
def PAR(img):
    backbone = resnet50()
    classifier = BaseClassifier(nattr=26)
    model = FeatClassifier(backbone, classifier)
    if torch.cuda.is_available():
        model = torch.nn.DataParallel(model).cuda()
    model_path = './pa100k_ckpt_max.pth'
    model = get_reload_weight(model_path, model)

    list = get_labels()
    model.eval()
    with torch.no_grad():
        output = model(img[None, ...]).float()
        predict = torch.sigmoid(output)

~~~