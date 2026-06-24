# Smart Flashcard Generator — Task List

## Backend
- [x] `config.py` — BaseSettings, env loading
- [x] `database.py` — Motor client, get_database
- [x] `dependencies.py` — get_current_user auth dependency
- [x] `models/user.py` — User Pydantic models
- [x] `models/flashcard.py` — Flashcard & FlashcardSet models
- [x] `services/auth_service.py` — Password hashing, JWT
- [x] `services/nlp_service.py` — NLP pipeline (NLTK + TF-IDF + T5)
- [x] `services/review_service.py` — Spaced repetition logic
- [x] `routers/auth.py` — Signup/Login endpoints
- [x] `routers/flashcards.py` — Generate/CRUD endpoints
- [x] `routers/review.py` — Review session endpoints
- [x] `main.py` — FastAPI app, CORS, routers, static files
- [x] `requirements.txt`
- [x] `.env`

## Frontend
- [x] `css/style.css` — Design system (Midnight Scholar theme)
- [x] `js/api.js` — API client with JWT auth
- [x] `js/toast.js` — Toast notification system
- [x] `js/auth.js` — Login/signup logic
- [x] `js/dashboard.js` — Dashboard logic
- [x] `js/create.js` — Flashcard creation logic
- [x] `js/review.js` — Review session logic
- [x] `index.html` — Auth page
- [x] `dashboard.html` — Dashboard page
- [x] `create.html` — Create flashcards page
- [x] `review.html` — Review session page

## Config & Docs
- [x] `.gitignore`
- [x] `README.md`

## Verification
- [x] Backend server starts without errors
- [x] Frontend served correctly
- [x] Auth flow works end-to-end
