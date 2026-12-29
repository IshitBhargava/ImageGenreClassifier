# ImageGenreClassifier
Classify art images into genres along with other features

# Dataset used: 
Size of this <a href="https://huggingface.co/datasets/huggan/wikiart">dataset</a> is roughly 33gb and can be easily downloaded from <code>Hugging Face</code> using the command line tool. I would recommend you to use to create an <code>Access Token</code> so you can download at a higher rate.
Usage:
```bash
hf auth login
hf download huggan/wikiart --repo-type dataset
```
The dataset is stored with a format known as .PARQUET which reduces the number of files and makes the management of data much easier.
The command seems to store the data in <code>.cache</code> directory, from where you can copy the data onto the work directory of the project. It is not possible to attach the dataset here since it is extremely large.
# AI Model
We have used the <code>efficientnet-b0</code> model from Google for the project. The model is available on <a href="https://huggingface.co/google/efficientnet-b0">Hugging Face</a>. 

