# PYTHON PROJECT 2 REPORT

# Team 2

## INTRODUCTION:

 We are going to perform different sequence classification and text classification models on some datasets where we have to predict the data based on the sequence and based on the category they belong to. In this report we are mainly going to focus on CNN and LSTM models which can be used to image classification and text classification and we are also going to apply some encoding processes which helps us to increase the accuracy of the predicted data.

## OBJECTIVE:

 The main Objective of this report is to classify the test data based on the trained data in a data set and to increase the accuracy of the prediction with less loss.

## METHODS:

•	In this project we are going to use the sequence classification  methods that are CNN that is convolutional neural network which is used to classify the images and also text in a given dataset.

•	LSTM model which is known as Long short term memory model network which is used for sequence classification which is really helpful in machine learning tasks like speech recognition etc,.

•	And we are going to apply auto encoder and embedded layers to the data to see how the accuracy of the predicted data changes.

## WORKFLOW:

      1)
•	 For this we are going to perform the text classification on the review’s sentiment dataset using CNN model.

•	First we have to upload all the packages needed and later import the dataset to a variable and now we have to separate the train data and test data.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/1.png)

Later that we have to perform the tokenization on the data to group the words that are similar.

• Later we have select the features and based on the features we are going to separate the data and predict it.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/2.png)

•Later apply the label encoder on the data so that all the non-numeric datasets are converted into the string dataset and later that we have to create our model.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/3.png)

•	We are using the CNN model here and we need to fit our data on to this model.

•	We calculated the loss and accuracy of the data and plotted it.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/4.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/5.png)

•	 Later we need to include the embedding layer to the model so if the accuracy changes and we did observe that accuracy is improved .

•	Later we observed the overfitting problem in this, this overfitting can be removed by using learning rate .


![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/6.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/7.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/8.png)


2)	We are going to import all the packages that are needed for the program and we are going to use the 20 news groups dataset for this task, our task here is to classify the text using LSTM model.

•	so first we are going to create a file and add the 20news groups data onto that file later, we are gonna create a add this file to the already existing file, the 20newsgroups data is a live data so for more information belong to same category we going to create different files and append them later.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/9.png)

•	Now split the data into training data and testing data using train test split model.

•	Later select the stop words and separate them from the data file, we need to separate the stop words because they make the prediction go wrong sometime and these words are not really useful in the prediction.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/10.png)


•Later, based on the certain features we extract the data and tokenize the data so the data falls under the same category, later that remove the stop words and after that now we have the train and test data calculate the length of the data and now we can print the data under the tokenizing.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/11.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/12.png)

•Later, now encode the data so that all the datatypes of the words will be same later,and we are going to apply the embedding layer In it and then create the model and later that apply the model for the filtered data.

![](https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/13.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/14.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/15.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/16.png)

• Later that predict the accuracy and loss.

• And later we are plotting the accuracy and loss using matplot lib.

 ![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/17.png)

And we observed a overfitting problem in this.

3)	 

In this task we are going to perform the image classification using CNN model, so in this we train our model with some images and later our model will predict the test image based on the training image.  
        
![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/18.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/19.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/20.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/21.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/22.png)

So, first import all the required packages and later that we are going to read the dataset into a variable,now in this select the columns which you are gonna use for the prediction and select the test column and save them in different variables and print the test column, here we are taking the common name column as the test column.

Later, now we have to train the model, for that import the images that belong to different categories and later that specify the properties for that certain category, later apply this model on the test image and check the output.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/23.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/24.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/25.png)

And calculate the accuracy and loss and predicted value to the actual value.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/26.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/27.png)

We are going to plot the accuracy and loss.

After that apply scaling on the data , so this improves the accuracy because scaling helps the model to consider all the data in an equal value.

After that calculate the accuracy and loss and plot them.

4)

In this task we are going to train our model on the 20 news groups data headlines and comments and we are going to predict the headline of the dataset.

For this first import all the packages needed and now we have to import the dataset.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/28.png)

After that extract all the headlines and comments from the dataset and save them in a folder and we are going to train this data to the model.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/29.png)

Now we are going to give the model a sample data and it has to predict the comment and headline for the given data.

Now, separate the data as train and test data using train test split model.

After that we have to apply the tokenization to the dataset and later store it, now create a model to predict the data which is a sequential model and feed the trained and test data to the model.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/30.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/31.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/32.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/33.png)

Calculate the accuracy of the predicted data and observe the output.

5)

 In this we are going to apply autoencoding on the data set given and later we are going to feed this data any sequential classifying model and observe the accuracy and later that we are going to apply PCA model on the data and apply the sequential model later and observe the best one. 

First we have to import all the packages needed and later that we should create a variable and load and read the dataset into it,

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/34.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/35.png) 

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/36.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/37.png)

Now we have to apply auto encoder on this data which helps to convert each datatype into a similar one so the model doesn’t create preferences among the datatypes.

Later we are going to divide the data into train data and test data, now we are going to apply CNN model on the data and we are going to predict the images and later that we are going to calculate the accuracy.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/38.png) 

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/39.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/40.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/41.png)

And we are going to plot the accuracy and loss.

Now we are going to apply PCA on the dataset and later we are going to feed this data onto CNN model and calculate the accuracy and loss again and compare the plots in the both cases and decide on which is a good model.

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/42.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/43.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/44.png)

![]( https://github.com/RoshiniVarada/PythonProject2/blob/master/outputs/45.png)

We observed that the accuracy is more when we do apply the auto encoder and then sequential model on the dataset.

## DATASETS:

The datasets we are going to use in this project are review’s sentiment dataset,20news groups , 10-monkey species and Cifar_10 dataset and in the text classification task we are going to use information from Newyork Times Headlines and comments.

1st Question:
https://drive.google.com/drive/folders/1StULLg3upQ24LoxDirsqSBVXzg1Q_Cij

2nd Question:
https://drive.google.com/drive/folders/1apbbjmYR_BBzl9mT2ZygSyCVPqp-6LjV

3rd Question:
https://drive.google.com/drive/folders/1wYGvd62UFyeoyq3kOlIspPti48KhqEP0

4th Question
https://drive.google.com/drive/folders/1pydNdvIxDujpfb3eJqD1W5m-o58gkfsA

5th Question 
From the library

## PARAMETERS:

The parameters we are going to take into consideration in order to evaluate the precision of our model and to figure out which model is best we are considering accuracy and loss.

## EVALUATION AND DISCUSSION:

While doing this project we observed that embedding layer and autoencoding and scaling helps with better accuracy.

We did faced with the occurrence of overfitting in the data which doesn’t really help with the data prediction and we did discuss on how to remove this and we figured out that using learning rate will eliminate this

## CONCLUSION:

In this project we implemented sequential classification  models on different data sets ,we did image classification and text classification and we observed that embedding layer, auto encoding improves the accuracy of the data prediction and when compared to CNN model LSTM has better results and in machine learning LSTM is the mostly use model in the neural networks.

## VIDEO LINK:
https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=1982343f-f8ef-4a88-9c50-ac080034d724




