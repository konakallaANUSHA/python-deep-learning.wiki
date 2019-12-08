# PYTHON LAB_2

# INTRODUCTION:

This lab report is about the Deep learning models and libraries. Machine learning Algorithms like Linear and Logistic Regression, Graph using TensorFlow to display Loss and Accuracy, Parameters like (Optimizer, learning rate, batch size, activation function). Image classification and Text classification using CNN – Convolutional Neural Networks, LSTM- Long Short-Term Memory and Auto-encoders.

### TASK_1:Build a Sequential model using keras to implement Linear Regression using Breast_cancer dataset

**Approach:**

* Build a Sequential model using keras to implement Linear Regression

* For this purpose we have chosen Breast_cancer dataset, so that we have trained the model and to predict weather the patient has a breast cancer or not!

* Imported the data and normalized the whole data using the standard scalar function and splited the data into x_train and y_train

* Developed a sequential model with 3 layers by relu, sigmoid activation layers and used an adam optimizer with a learning rate of 0.001 with 50 epochs , and evaluated on test data got an accuracy of 92%

* By using the tensor-board callback function plotted the graph and scalars(loss&accuracy)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T1_code.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T1-graph.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T1_scalars.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T_1op.png)

### TASK_2:Implement Logistic Regression on hear_disease dataset

* The task is to implement the logistic regression on hear_disease data set, that is to classify the persons who has heart disease and who don't!

* Imported the data and normalized the whole data using the standard scalar function and splited the data into x_train and y_train

* Developed a sequential model with 3 layers by relu, sigmoid activation layers and used an adam optimizer with a learning rate of 0.01 with 100 epochs , and evaluated on test data got an accuracy of 86.85%

* By using the tensor-board callback function plotted the graph and scalars(loss&accuracy)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T2_code.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T2_graph.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T2_scalars.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T2_OP.png)

### TASK_3:Implement the image classification with CNN model on natural-images dataset

* The task is to implement the text classification using the Convolutional_neural_networks, for that we have chosen natural-images dataset, in which it has 8 different types of classes namely person, fruit, car, cat, motorbike, dog, flower!

* Resized the images to 32*32 and normalized the pictures and performed the label encoding on y labels and splited the whole data as train and test

* Developed a sequential_cnn model with two conv_2d layers, two maxpool2d layers, two dropout layers and a faltten layer and two dense layer with an adam optimizer and 40 epochs

* For the last dense layer specified neuron count as 8 coz, there are 8 different classes and chosen the softmax activation layer as it works on probability and works good for multi class classifications!

* and finally obtained the classification report and plotted the loss and accuracy using the history object; the obtained accuracy is about 88.9%

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T3_CODE.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T3_history%20graph.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T3_op.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/classification%20report.png)

### TASK_4:Implement the text classification with CNN model on movie reviews dataset

* The task is to implement the text classification with CNN model on movie reviews dataset

* Loaded the train and test datasets and transformed data into lower case and removed the unnecessary punctuation marks and tokenized the data and transformed the tokenized text to sequence.

* Developed a sequential_cnn model with two conv_1d layers, two maxpooling_1d layers, two dropout layers and a faltten layer and two dense layer with an adam optimizer with learning rate of 0.001 and 40 epochs

* For the last dense layer specified neuron count as 5 coz, there are 5 different classes and chosen the softmax activation layer as it works on probability and works good for multi class classifications!

* The final accuracy we got is around 75%

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T4_code.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T4_summary.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T4_op.png)

### TASK_5:Implement the text classification with LSTM model on movie reviews dataset

* The task is to implement the text classification with LSTM model on movie reviews dataset

* Loaded the train and test datasets and transformed data into lower case and removed the unnecessary punctuation marks and tokenized the data and transformed the tokenized text to sequence.

* Developed a sequential_LSTM model with two LSTM layers, one dropout layer and two dense layer with an adam optimizer with learning rate of 0.001 and 40 epochs

* For the last dense layer specified neuron count as 5 coz, there are 5 different classes and chosen the softmax activation layer as it works on probability and works good for multi class classifications!

* The final accuracy we got is around 65%

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T5_code.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T5_summary.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T5_op.png)

### TASK_6:Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyper-parameters to attain good accuracy and show the results.

* When compared the results of TASK_4 and TASK_5 where the accuracies are 75% (for CNN for text classification) and 65% (for LSTM for text classification) I would say that for this particular data_set CNN worked best when compared with LSTM

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T4_op.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T5_op.png)

### TASK_7:Apply Auto-encoders on MNIST dataset and show the encoding and decoding on a particular image.

* Loaded the data from MNIST dataset and normalized the data and converted it into the array of number

* developed the auto encoder model with encoder and decoder layers and fitted the data with 50 epochs

* Using the history label plotted the accuracy and loss graphs and using the encoder and decoder models which are constructed from corresponding layers plotted the encoded and decoded and encoded images using matplot!

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T7_code1.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T7_code2.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/T7_history_plots.png)

![](https://github.com/konakallaANUSHA/python-deep-learning/blob/master/LAB_2/SCREEN_SHOTS/ip%2Cdecoded%2Cencoded%20images.png)

[VIDEO_LINK: ](https://youtu.be/dWyro1kmv2Y) 