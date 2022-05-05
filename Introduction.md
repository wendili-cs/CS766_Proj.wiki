# Background
Vehicle license plate recognition is of strong practical value. The most critical step in the recognition process is character identification.

In general, the environment where a classifier works is diversified and different from the environment of training. For example, a plate recognition classifier may be trained on a sunny day and used on a rainy day, or even a snowy night. It means the training environment is usually different from the inference environment. Thus, a strong generalization capability is essential for a good classifier.

Thus, the difference between the training environment and the inference environment harms the performance of the recognition model.

# Building Dataset
We collect data from the Chinese City Parking Dataset (CCPD), which is a large and comprehensive license plate dataset. The original dataset contains images with labeled bounding boxes.

![](https://github.com/wendili-cs/CS766_Proj/blob/main/wiki_imgs/1.png)

To obtain a dataset available for training, we first crop all the license plate parts with the given bounding box, then split them into separate characters.

## Split into Separate Characters
To split each license plate image, we convert the RGB image into a binary image. Binarization adopts the threshold k which satisfies:

<img src="http://chart.googleapis.com/chart?cht=tx&chl=k = \arg\max_k \frac{[u_r w(k) - v(k)]^2}{w(k)(1-w(k))}" style="border:none;">

The next step is separating the image into segments containing single characters. The license plates contain all numbers and all capital English characters except **O** and **I**. An accurate segmentation directly helps boost the performance of classification by providing legitimate and clear inputs. We adopt Vertical Projection to separate each character on the license plate.
