# Compareason Price Comparison

Compareason brings scraped product listings into a React comparison interface backed by a FastAPI API.

The FastAPI backend normalizes product listings for comparison. The React and Vite frontend provides the search interface. See the [API usage guide](USAGE_GUIDE.md) for request examples.

## Run locally

Run the API from the repository root in an activated Python virtual environment:

```sh
python -m pip install -r requirements.txt
python -m playwright install chromium
cd backend
python -m uvicorn main:app --reload
```

In a separate terminal, start the frontend from the repository root:

```sh
cd frontend
npm ci
npm run dev
```

The API reference is at [localhost:8000/docs](http://localhost:8000/docs).
