# IMDB-Sentiment-Analysis-using-RNN
Sentiment analysis of IMDB movie reviews using a simple RNN built with PyTorch, trained on 50K reviews to classify positive vs negative sentiment
# IMDB Sentiment Analysis using RNN

## About This Project
I built a Recurrent Neural Network (RNN) to classify movie reviews from the IMDB dataset as either positive or negative. The model takes a written review as input and predicts the sentiment behind it.

## Dataset
- **Source:** [IMDB Dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) (Kaggle)
- **Size:** 50,000 movie reviews
- **Classes:** Positive and Negative
- **Split:** 80% Training / 20% Testing

## What I Did

### Text Preprocessing
I started by cleaning the reviews — converted everything to lowercase and tokenized the text into individual words. Then I built a vocabulary from all the words in the dataset, encoded each word as a number, and padded all reviews to the same length so they can be fed into the model.

### Model Architecture
I used a simple RNN built with PyTorch:

| Layer | Details |
|-------|---------|
| Embedding | vocab_size, 128 dimensions |
| RNN | 128 hidden units |
| Fully Connected | 128 -> 2 (positive/negative) |

### Training
- Optimizer: Adam (lr=0.001)
- Loss Function: CrossEntropyLoss
- Epochs: 5
- Batch Size: 32

## Results

- **Test Accuracy:** ~46.00%


### Training Loss
The plot below shows how the training loss decreased over epochs, indicating the model was learning.

![Training Loss](Training_loss.png)

## Tools Used
- Python 3
- PyTorch
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab

## How to Run
1. Open the notebook in Google Colab
2. Upload the IMDB dataset file (IMDB-Dataset.xlsx) when prompted
3. Run all cells in order

## Project Structure
```
imdb-sentiment-analysis-rnn/
├── README.md
├── IMDB_Sentiment_Analysis_RNN.ipynb
└── training_loss.png
```

## Author
**Dana Alsubaie** — [GitHub](https://github.com/itsglowdan)
