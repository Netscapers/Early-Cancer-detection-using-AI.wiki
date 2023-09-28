Welcome to the Early-Cancer-detection-using-AI wiki!

The original dataset had many missing files and redundant image folders for each patient. After considerable effort in collecting accurate data from the dataset, We successfully compiled a four-class dataset. After 16 hours of training, our model is now capable of predicting cancer types. We have attached the model's training result image and a zip file containing lung CT scan images used to predict the cancer type by the trained AI model.

The model was trained on 4 classes, namely A, B, E, and G, which represent different cancer types: Adenocarcinoma (A), Small Cell Carcinoma (B), Large Cell Carcinoma (E), and Squamous Cell Carcinoma (G).

The overall accuracy of the model is 84%, and it could have reached 88% if the size of the E-labelled data provided by the cancer archive were similar to the other classes. The distribution of data across the classes is as follows:

Class A dataset: 11,000 images
Class B dataset: 1,740 images
Class E dataset: 178 images
Class G dataset: 4,500 images

Among the four classes, the model demonstrated outstanding performance on the test data for classes A, B, and G. However, the class E faced challenges due to the limited amount of training data available. This scarcity hindered the model's ability to learn the distinctive features of class E, resulting in a relatively lower performance for this category.

It's important to note that the model's ability to detect cancer type may vary, and there might be instances where it cannot accurately identify the type in certain images.

source & reference:

image datasets: 
https://www.cancerimagingarchive.net/access-data/

Github:
https://youtube.com/watch?v=7YYdpBidyDc&feature=shares

Reference:
https://youtube.com/watch?v=7YYdpBidyDc&feature=shares

https://pubmed.ncbi.nlm.nih.gov/34694896/

https://aacrjournals.org/cancerres/article/79/21/5463/657598/Use-of-Natural-Language-Processing-to-Extract

