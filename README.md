# CSE-330-Machine-Learning-Project---Dog-Breed-Aware-Caption-Generator

## Goal:

Our goal is develop a caption generator which is dog breed aware. In other words our caption generator generates captions as usual but if there is any dog present in the image , then instead of simply writing the word "dog" it can identify the breed of the dog correctly.


## Project Supervisor :

**Md. Shariful Islam Bhuyan**  

***Associate Professor<br>
Department of Computer Science and Engineering<br>
Bangladesh University of Engineering and Technology<br>
Dhaka 1000, Bangladesh***<br>

## Team Information:

**Team Name: NeoPhyte**

Member 1 : Nujhat Sadia <br>
Student ID: 2105174 <br>
Member 2 : Nusrat Jahan Nidhi <br>
Student ID: 2105168 <br>


# WORKFLOW :

## Working Platform :
 Kaggle Notebook

## Dataset :

We are using [Flickr 8k Dataset](https://www.kaggle.com/datasets/adityajn105/flickr8k) for our project. It contains 8000 images and each image has 5 captions. The dataset is divided into three parts: training set, validation set, and test set. The training set contains 6000 images, the validation set contains 1000 images, and the test set contains 1000 images.

## Methodology :

### Data Preprocessing and Feature Extraction:

We are using a pre-trained model called VGG16 for feature extraction from the images. We are using LSTM (Long Short-Term Memory) for generating captions.


To work with the dataset , firstly we preprocessed the caption.txt and extracted the image features. The reason for preprocessing the captions is to remove any unwanted characters and to convert the captions into a format that can be used for training the model. After preprocessing the captions, we extracted the features from the images using the VGG16 model. The extracted features are then used for training the LSTM model.

### Train Test Splitting:

We split the dataset into training and test set by 90:10 ratio. We used 90% of the data for training the model and 10% of the data for testing the model.


### Dog Breed Awareness :

We utilized a pre-trained Vision Transformer (ViT) model from the Hugging Face Hub, specifically:

[](wesleyacheng/dog-breeds-multiclass-image-classification-with-vit)

This model is fine-tuned for multi-class dog breed classification.

We integrated the ViT model into our caption generation pipeline. During the caption generation process, if the model detects a dog in the image, it uses the ViT model to identify the breed of the dog and incorporates that information into the generated caption instead of simply using the word "dog". This allows our caption generator to be more specific and informative when describing images that contain dogs.


### Model Training:

After preprocessing the captions and extracting image features using VGG16, we trained our caption generation model using a CNN–LSTM based encoder–decoder architecture.

In our model, the image features extracted from VGG16 are used as the image input. The textual captions are tokenized and converted into numerical sequences. These sequences are then padded to maintain equal length and passed into an Embedding layer followed by an LSTM layer.

During training, we used a technique called teacher forcing. Instead of predicting the whole caption at once, the model learns to predict the next word step by step. At each time step, the model takes the image features and the partial caption as input and tries to predict the next correct word.

The image feature vector and the LSTM output are combined and passed through fully connected (Dense) layers. The final layer uses a softmax activation function to predict the probability distribution over the entire vocabulary. The word with the highest probability is selected as the predicted word.

We compiled the model using the categorical cross-entropy loss function, since predicting the next word is a multi-class classification problem. The Adam optimizer was used to update the model weights during training.

To avoid memory overflow and session crash, we implemented a custom data generator that feeds the data in batches. The model was trained for multiple epochs, where in each epoch the model iteratively learned to improve its next-word prediction capability.

Through this training process, the model learns to generate meaningful captions based on image content. Later, the dog breed classification module enhances the caption by replacing the generic term "dog" with the predicted specific breed name when applicable.

### Caption Generation for Image:

We have implemented helper functions to generate caption from input image after training the model. 

- `predict_caption(model, image, tokenizer, max_length) ` : This  function takes the trained model, an input image, a tokenizer, and the maximum length of the caption to be generated. It returns the predicted caption for the given image.

- `generate_caption(image_path) ` : This function takes the path of an input image, preprocesses the image, and uses the trained model to generate a caption for that image. It also incorporates the dog breed classification if a dog is detected in the image. this function is for the kaggle dataset only.

- `generate_caption_external(image_path) ` : This function is similar to `generate_caption` but it is designed to work with external images that are not part of the Kaggle dataset. It preprocesses the input image, generates a caption using the trained model, and incorporates dog breed classification if applicable.


