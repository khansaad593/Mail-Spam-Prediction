# Spam Message Classifier

Sorts messages into spam or genuine ("ham") using Python and scikit-learn.

## Result

**96.6% accuracy** on 1,115 messages the model had not seen (96.7% on training data).

## How it works

1. Load 5,572 labelled messages and fill in blanks.
2. Split them 80/20 into training and test sets.
3. Turn the text into numbers with TF-IDF.
4. Train a logistic regression model and check its accuracy.
5. Classify a new message.

## Run it

Open `Spam_Mail_Prediction.ipynb` in Google Colab. The dataset is not included: add a `mail_data.csv` file with `Category` and `Message` columns, and update the file path if needed.

## Next steps

Accuracy alone can hide missed spam, so I would add precision, recall and a confusion matrix.

**Tools:** Python, Pandas, scikit-learn
