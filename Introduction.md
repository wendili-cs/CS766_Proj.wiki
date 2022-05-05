# Background
Vehicle license plate recognition is of strong practical value. The most critical step in the recognition process is character identification.

In general, the environment where a classifier works is diversified and different from the environment of training. For example, a plate recognition classifier may be trained on a sunny day and used on a rainy day, or even a snowy night. It means the training environment is usually different from the inference environment. Thus, a strong generalization capability is essential for a good classifier.

Thus, the difference between the training environment and the inference environment harms the performance of the recognition model.

# Building Dataset
We collect data from the Chinese City Parking Dataset (CCPD), which is a large and comprehensive license plate dataset. The original dataset contains images with labeled bounding boxes.