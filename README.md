# Quishing-Detection

A deep-learning-based cybersecurity project for detecting malicious QR codes (Quishing) and phishing URLs using MobileNetV3-Small and URLBERT-Tiny v6. Built with PyTorch and Google Colab, the project explores transfer learning, QR image classification, and URL analysis to identify potential phishing threats.

This repository also contains the web application that runs the two trained models: a React website and a FastAPI backend.

## What the website does

- **Check a link**: paste a URL; the URL model returns a verdict (benign or malicious) and a model score.
- **Scan a QR image**: upload a picture; the backend decodes the QR code, runs the image model on the picture, and, if the code holds a web link, runs the URL model on that link too.
- **Use the camera**: take a still photo of a QR code and scan it the same way.

The site shows only what the models return. It does not invent extra signals such as domain age or certificate checks. The score is a model score, not a probability. A decoded link is shown as plain text and is never opened for you.

## Privacy

The backend is stateless. It keeps no images, URLs or results, does not log what you submit, and never fetches a submitted URL. The browser stores no scan history.

## Layout

| Folder | What it is |
|---|---|
| [`frontend/`](frontend/README.md) | React 19, Vite, TypeScript, Tailwind v4, Three.js |
| [`backend/`](backend/README.md) | FastAPI service that loads the two models |
| [`frontend/docs/API_CONTRACT.md`](frontend/docs/API_CONTRACT.md) | Request and response shapes between the two |
| [`frontend/docs/ML_QUESTIONS.md`](frontend/docs/ML_QUESTIONS.md) | Model settings the model owners must confirm |

## Run it locally

You need Node.js 20+ and Python 3.10+.

```powershell
# 1. Backend (see backend/README.md for the one-time setup)
cd backend
.venv\Scripts\activate
uvicorn app.main:app --port 8000

# 2. Frontend, in a second terminal
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. Without model files the backend still starts, and the site shows that the models are not loaded.

To try the interface without a backend, run `npm run dev:mock` in `frontend/`. That mode is labelled as demo output on screen.

## Add the trained models

Model weights are not stored in git. Put the QR model at `backend/models/qr/model.pt` and the saved URL model folder in `backend/models/url/`. Details and the settings to confirm (which class is malicious, threshold, image size, normalization, max token length) are in [`backend/models/README.md`](backend/models/README.md).

## Tests

```powershell
cd backend; pytest        # 33 tests
cd frontend; npm test     # 20 tests
```

The backend tests use tiny random stand-in models to check the loading code. They say nothing about the accuracy of the real models.

## Status

- Website and backend work end to end with stand-in models.
- Real trained models have not been run through the site yet.
- Camera capture has not been tested in a regular browser.

## Team

University project by Azhar Ali, Faizan Memon and Amar Jaleel. Amar built the website and the backend; the two models are trained by teammates.
