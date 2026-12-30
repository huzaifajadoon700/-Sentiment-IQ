# Sentiment-IQ

A web app that tells whether a piece of text is positive, negative or neutral, and shows how confident the result is.

## How it works

```mermaid
flowchart LR
    A["React app (port 3000)"] --> B["Express API (port 5000)"]
    B --> C["Flask ML service (port 8000)"]
```

1. You type a text in the React app.
2. The Express API checks the input and sends it to the ML service.
3. The ML service runs a scikit-learn model and returns the sentiment with a confidence score.

The version for Vercel (the `api` folder) does not run the ML model. It uses a simple list of positive and negative words instead.

## Built with

| Part | Technology |
| --- | --- |
| Frontend | React 18, TypeScript, Axios |
| Backend | Node.js, Express |
| ML service | Python, Flask, scikit-learn, NLTK |

## Folders

| Folder | Contents |
| --- | --- |
| `frontend` | React app |
| `backend` | Express API |
| `ml-service` | Flask service that loads the model and makes predictions |
| `api` | Serverless functions for Vercel |

## Run it locally

You need Node.js 16 or newer and Python 3.8 or newer. The trained model files are not in this repository, so the ML service needs your own model and vectorizer files.

```bash
# 1. ML service
cd ml-service
pip install -r requirements.txt
python app.py

# 2. Backend, in a second terminal
cd backend
npm install
npm run dev

# 3. Frontend, in a third terminal
cd frontend
npm install
npm start
```

Open `http://localhost:3000`.

## API

| Method | Address | Use |
| --- | --- | --- |
| POST | `/api/sentiment/analyze` | Analyze one text |
| POST | `/api/sentiment/batch` | Analyze several texts |
| GET | `/health` | Check that the service is running |

```bash
curl -X POST http://localhost:5000/api/sentiment/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "I love this!"}'
```

## Author

Huzaifa Jadoon. [LinkedIn](https://linkedin.com/in/hkjadoon) · [Fiverr](https://www.fiverr.com/huzaifakhan155)
