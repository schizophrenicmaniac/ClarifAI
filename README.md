# ClarifAI

ClarifAI is a study assistant for students. You create topics, attach your notes as text or PDF, ask questions that are answered with the help of those notes, and generate practice assessments for any subject. It consists of a Django REST API in `backend/` and a Flutter app in `frontend/`.

## Features

Registration is confirmed by email. The API sends a six-digit code that expires after ten minutes and allows five attempts, and the account is created only once the code has been verified. After that, users sign in with a username and password and receive JSON Web Tokens.

Topics group study material by class and subject matter. A topic can be created with a PDF, in which case the API extracts its text and stores it as a note. The API also accepts plain-text notes for an existing topic. Notes belong to the user who created them, and the API rejects requests that refer to another user's topic.

Questions are asked against a topic. The API looks for the most relevant notes in that topic and passes them to Google Gemini along with the question. If nothing relevant is found, or the search fails, Gemini answers from the question alone. Each response says whether notes were used and includes their text, which the app shows below the answer.

Assessments are generated from a subject, a topic and a difficulty of easy, medium or hard, which ask Gemini for 5, 7 or 10 questions respectively. The prompt targets the Indian school and college curriculum and mixes multiple-choice, short-answer and problem-solving questions. The app presents the result as a quiz with a score and an answer review at the end. Multiple-choice answers are compared with the answer key, while written answers receive full marks if they are not blank. Assessments use only the subject, topic and difficulty, not the stored notes.

## How it works

The Flutter app talks to the API over HTTPS and keeps its tokens and list of topics in local storage on the device. The API has no endpoint for listing topics, so a new installation starts with an empty list even for an existing account.

The API stores users, verification codes, topics and notes in a relational database, which is SQLite by default and PostgreSQL when `DATABASE_URL` is set. When a note is saved, its text is turned into a 768-dimension vector with Google's `text-embedding-004` model and stored in Pinecone together with the user and topic identifiers.

When a question arrives, the API checks that the topic belongs to the user, embeds the question with the same model, and asks Pinecone for the five closest notes with matching user and topic identifiers. It then loads those notes from the database and sends them to Gemini as context.

## Tech stack

| Area | Technology |
| --- | --- |
| API | Python 3.12, Django 6.0, Django REST Framework, Simple JWT |
| Database | SQLite or PostgreSQL |
| Vector search | Pinecone |
| Language and embedding models | Google Gemini through `google-generativeai` |
| PDF text extraction | PyPDF2 |
| Email | Resend through `django-anymail` |
| Serving | Gunicorn and WhiteNoise |
| App | Flutter with `provider`, `http`, `shared_preferences`, `file_picker` and `flutter_markdown` |

## Project structure

```
.github/workflows/    CI and deployment workflows
backend/
  core/               Django settings, root URLs, WSGI and ASGI entry points
  accounts/           Registration, email verification, login and logout
  topic/              Topics and PDF upload
  knowledge/          Notes, embeddings and Pinecone access
  query/              Question answering
  assessment/         Assessment generation and HTML templates
  build.sh            Install, collect static files and migrate
  requirements.txt    Python dependencies
  .env.example        Sample environment file
frontend/
  lib/models/         Data classes for API responses
  lib/services/       API client and authentication state
  lib/pages/          Screens
  lib/widgets/        Theme and shared widgets
  android/ ios/ web/  Platform projects
```

## Running the backend

Use Python 3.12, the version the CI workflow uses. Django 6.0 does not support older versions, and the pinned `psycopg2-binary` release has no prebuilt packages for newer ones.

```bash
git clone https://github.com/schizophrenicmaniac/ClarifAI.git
cd ClarifAI/backend
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Edit `.env` as described in the next section. For local work, add these two lines so that debug mode is on and verification codes are printed in the terminal instead of being emailed:

```
DEBUG=True
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
```

Then create the database and start the server:

```bash
python manage.py migrate
python manage.py runserver
```

The API is now available under `http://localhost:8000/api/`. To use the Django admin at `http://localhost:8000/admin/`, create an account with `python manage.py createsuperuser`. The admin shows Django's built-in users and groups; the project's own models are not registered there.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `GOOGLE_API_KEY` | Google Gemini API key. Needed for questions, notes and assessments. |
| `GEMINI_MODEL` | Gemini model for answers and assessments. Defaults to `gemini-2.5-flash`. |
| `PINECONE_API_KEY` | Pinecone API key. Without it, notes are saved but not indexed, and questions are answered without them. |
| `PINECONE_INDEX_NAME` | Name of the Pinecone index. Defaults to `knowledge-notes`. |
| `DEBUG` | Turns on Django debug mode when set to `True`. Off by default. |
| `ALLOWED_HOSTS` | Comma-separated host names the API answers to. Defaults to local addresses. Hosts under `onrender.com` are always allowed. |
| `DATABASE_URL` | PostgreSQL connection URL. The connection requires SSL. SQLite is used when this is empty. |
| `EMAIL_BACKEND` | Django email backend. Defaults to Resend. |
| `EMAIL_HOST_PASSWORD` | Resend API key, despite the name. |
| `DEFAULT_FROM_EMAIL` | Sender address for verification emails. |

The sample file also lists `SECRET_KEY`, `PINECONE_ENV`, `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USE_TLS` and `EMAIL_HOST_USER`. The code does not currently read any of these.

Create the Pinecone index yourself before adding notes, with 768 dimensions and the cosine metric. The code tries to create a missing index, but that call does not work with the pinned Pinecone client.

## Running the app

The committed `pubspec.lock` matches Flutter 3.41.5. From the repository root:

```bash
cd frontend
flutter pub get
flutter run
```

By default the app uses the hosted API. To use a local one, pass its address when starting the app:

```bash
flutter run --dart-define=API_BASE_URL=http://localhost:8000
```

On the Android emulator, use `http://10.0.2.2:8000` instead, which is the emulator's address for the host machine.

`flutter build web` produces a browser version. PDF upload depends on access to local files and is meant for the mobile app.

## API reference

All paths start with `/api`. Apart from registration, login and token refresh, every endpoint expects an `Authorization: Bearer <access token>` header. Access tokens last 60 minutes and refresh tokens last 7 days. Refreshing returns a new refresh token and invalidates the old one.

| Method and path | Purpose | Fields |
| --- | --- | --- |
| `POST /accounts/register/send-otp/` | Email a verification code | `email` |
| `POST /accounts/register/verify-otp/` | Verify the code and create the account | `email`, `username`, `password`, `password2`, `otp` |
| `POST /accounts/login/` | Get access and refresh tokens | `username`, `password` |
| `POST /accounts/token/refresh/` | Exchange a refresh token | `refresh` |
| `POST /accounts/logout/` | Invalidate a refresh token | `refresh` |
| `GET /accounts/me/` | Get the current user | |
| `POST /topic/create/` | Create a topic | `class_name`, `topic`, optional PDF file `notes` |
| `POST /knowledge/create/` | Add a text note to a topic | `topic` (ID), `content` |
| `POST /query/ask/` | Ask a question about a topic | `topic` (ID), `question` |
| `POST /assessment/generate-from-topic/` | Generate an assessment as JSON | `subject`, `topic`, optional `class_name` and `difficulty` |
| `GET /assessment/render-from-topic/` | Generate an assessment as an HTML page | Same fields, as query parameters |

A question and its response look like this:

```http
POST /api/query/ask/
Authorization: Bearer <access token>
Content-Type: application/json

{
  "topic": "550e8400-e29b-41d4-a716-446655440000",
  "question": "What is photosynthesis?"
}
```

```json
{
  "answer": "Photosynthesis is the process by which plants...",
  "context": ["Text of a matching note..."],
  "used_rag": true
}
```

## Testing

The backend tests replace Gemini and Pinecone with mocks, so they need no API keys. Run them from `backend/`:

```bash
python manage.py check
python manage.py test
```

The Flutter app has no tests of its own. Run `flutter analyze` in `frontend/` to check it for problems.

## Continuous integration and deployment

`backend-ci.yml` runs on every push to a branch other than `main`. It installs the backend, runs the system checks, migrations and tests, and then, if everything passes, merges the branch into `main` automatically. Pushing a branch is therefore enough to merge it.

`backend-cd.yml` runs on pushes to `main`. It connects to a server over SSH, updates the checkout in `/var/www/clarifai`, installs dependencies, runs migrations, collects static files and restarts Gunicorn. It needs the repository secrets `SSH_HOST`, `SSH_USER` and `SSH_KEY`, plus `SSH_PORT` if the server does not use port 22, and fails without them.

The hosted API that the app uses by default runs on Render and is separate from that workflow. `backend/build.sh` installs dependencies, collects static files and applies migrations, and the application can be served from `backend/` with `gunicorn core.wsgi:application`.

## License

ClarifAI is released under the MIT License. See [LICENSE](LICENSE).
