# ImageGenreClassifier
Classify art images into genres, styles along with other features.

In the future, it will also try to identify the artist (the dataset does have some artist classes) and also estimate the price.
<hr>

# Dataset used: 
After relatively little search, it turns out there is a dataset known as <code>Wikiart</code>. It was available on Kaggle and Hugging Face, but the Hugging Face dataset is easier to use because it has the genre, style and artist as columns in the <code>.PARQUET</code> files. 
This dataset has 81,444 art images, which are probably enough to train an AI model.

Size of this <a href="https://huggingface.co/datasets/huggan/wikiart">dataset</a> is roughly 33gb and can be easily downloaded from <code>Hugging Face</code> using the command line tool. I would recommend you to use to create an <code>Access Token</code> so you can download at a higher rate.
Usage:
```bash
hf auth login
hf download huggan/wikiart --repo-type dataset
```
The dataset is stored with a format known as .PARQUET which reduces the number of files and makes the management of data much easier.
The command seems to store the data in <code>.cache</code> directory, from where you can copy the data onto the work directory of the project. It is not possible to attach the dataset here since it is extremely large.
<hr>

# ML Model
We have used the <code>efficientnet-b0</code> model from Google for the project. The model is available on <a href="https://huggingface.co/google/efficientnet-b0">Hugging Face</a>. 
We have also added it here in the <code>efficientnet-b0</code> directory. In the future, we can try the higher models such as b1 or b2 for better performance, but they will require significantly more compute.
This model is a CNN (Convolutional Neural Network) with approximately 5.3 million parameters in it.
<hr>

# Results
The results have been shown in the directories' respective README files.
<hr>

# Limitations 
<ol>
  <li>It needs quite a lot of compute</li>
  <li>It is not possible to achieve very high accuracies and this can result in wrong identification sometimes</li>
</ol>
<hr>

