# Tymur's Portfolio Website

A personal portfolio website built with React and Vite. It shows who I am, my projects, my tech stack, and has a contact form with a feedback list.

## Features

- One-page layout with sections: About Me, My Projects, Contact, Feedbacks
- Two languages: English and German (auto-detected from the browser)
- Project cards with links to the GitHub repos
- Contact form that sends messages to a backend
- Feedback list loaded from the backend

## Tech Stack

- React 19
- Vite
- i18next / react-i18next (translations)
- Oxlint (linting)

## Getting Started

You need Node.js installed.

```bash
git clone -b dev https://github.com/Timure228/tymur_website.git
cd tymur_website
npm install
npm run dev
```

Then open the link shown in the terminal (usually `http://localhost:5173`).

### Scripts

| Command           | What it does                  |
|-------------------|-------------------------------|
| `npm run dev`     | Start the dev server          |
| `npm run build`   | Build for production (`dist`) |
| `npm run preview` | Preview the production build  |
| `npm run lint`    | Check the code with Oxlint    |

## Translations

Translation files are expected here:

```
src/locales/en/translation.json
src/locales/de/translation.json
```

This folder is listed in `.gitignore`, so it is **not** in the repo. Create these two files yourself, otherwise the app will not start.

The keys used in the code are:

`title`, `about_me_button`, `my_background_title`, `my_background_text`, `my_projects`, `face_describer_description`, `2d_game`, `2d_game_description`, `dating_app_description`, `feet_joke_text`, `send`, `thank_you_for_message`

## REST API

This repo is only the frontend. It uses a REST API from a separate backend: `tymur_website_backend` (Express + SQLite). Start the backend before using the contact form.

Base URL: `http://localhost:3000`

| Method | Endpoint        | Used in           | Purpose              |
|--------|-----------------|-------------------|----------------------|
| `POST` | `/api/feedback` | `ContactForm.jsx` | Send a new message   |
| `GET`  | `/api/feedback` | `Ratings.jsx`     | Get all feedback     |

### POST /api/feedback

Request body (JSON):

```json
{
  "name": "Your Name",
  "email": "you@example.com",
  "message": "Your text"
}
```

### GET /api/feedback

Returns a list of feedback entries. The frontend uses these fields:

```json
[
  {
    "id": 1,
    "name": "Your Name",
    "message": "Your text",
    "created_at": "2026-12-18 10:00:00"
  }
]
```

The endpoints above are the ones the frontend calls. The backend may have more.

## Project Structure

* Komponents
* Translations JSONs
* HTML
* CSS

## Projects Shown on the Site

- Face Describer
- 2D Game (JavaScript)
- Planetary Dating App (frontend and backend)

## Notes

- The backend URL is hardcoded as `localhost:3000`. Change it before deploying.