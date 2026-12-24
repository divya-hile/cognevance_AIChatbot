# AI Chatbot using NLP

A course-enquiry chatbot with intent recognition.

## Workflow
intents.json -> preprocessing (NLTK) -> TF-IDF -> Logistic Regression -> Flask UI

## Accuracy
48.3% (5-fold cross-validation on 60 sentences, 10 intents)

## Run
pip install -r requirements.txt
python app.py   (open http://localhost:5000)

## Limitation
Small hand-written dataset; replies are fixed per intent.
