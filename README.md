# Quiver

Quiver is a study and productivity web app built with Next.js and Supabase. You write notes in a rich text editor, organize them in folders with tags, and turn any note into a flashcard deck with one click using an LLM. It also has AI note summaries, suggested learning links, a deck gap checker, a Pomodoro timer with an accountability partner on WhatsApp, and a dashboard with an activity heatmap.

## Highlights

- **Notes to flashcards in one click.** A note's content is sent to a Groq hosted Llama 3 70B model, which returns 5 to 7 question and answer pairs as JSON. The API route extracts and validates the JSON before the cards are saved to a deck.
- **AI study helpers.** Summarize a note in 2 to 3 sentences, get 3 to 5 suggested resources for further reading, and ask the AI which important subtopic a flashcard deck is missing.
- **Accountability Pomodoro.** Focus, short break and long break modes. During a session the app shows focus check-ins, and if you do not respond in time it sends a WhatsApp message to an accountability partner through Twilio.
- **Full auth flow with Supabase.** Email and password sign up with email verification, Google and GitHub OAuth, forgot and reset password, email change and account deletion. A Next.js middleware refreshes the Supabase session and protects the dashboard.

## Features

**Notes**
- Rich text editing with TinyMCE
- Folders (create, rename, delete) and tags per note
- Links attached to notes
- AI summary and AI suggested links per note

**Flashcards**
- Decks with front and back cards and a flip animation
- Generate a deck from any note with AI
- Study mode with next and previous navigation
- AI suggestion of a missing subtopic for a deck

**Dashboard and profile**
- Counts of decks, folders, flashcards and notes
- Activity heatmap built from flashcard study activity
- Profile and settings pages, light and dark theme

**Pomodoro**
- Focus, short break and long break timers
- Focus check-ins and a WhatsApp alert to an accountability partner (Twilio)

The Quizzes page is a placeholder and is not built yet.

## Tech stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19 |
| Styling | Tailwind CSS 4, Framer Motion, next-themes, Lucide icons |
| Backend and auth | Supabase (Postgres, Auth, `@supabase/ssr`) |
| AI | Groq SDK (Llama 3 70B) |
| Editor | TinyMCE React, DOMPurify, html-react-parser |
| Messaging | Twilio WhatsApp API |
| Other | date-fns, react-calendar-heatmap, axios |

## Project structure

```
src/
  app/
    (auth)/          sign in, sign up, OAuth callback, verify email, forgot and reset password, terms
    (features)/      notes, notes/[noteid], flashcards, flashcards/[deckid], pomodoro, quizzes
    (misc)/          about, contact, privacy, profile, settings
    dashboard/       main dashboard with stats and activity heatmap
    api/
      ai/            note summary and suggested links (Groq)
      flashcards/    generate flashcards from note content (Groq)
      AISuggestions/ suggest a missing subtopic for a deck (Groq)
      sendWhatsApp/  send an accountability message (Twilio)
      user/          update email, delete account (Supabase admin)
    components/      sidebar, navbar, modals, heatmaps, inputs, theme context
  utils/supabase/    browser client, server client, session middleware
middleware.js        refreshes the session and guards /dashboard
```

Main Supabase tables used by the app: `users`, `folders`, `notes`, `note_tags`, `note_links`, `flashcard_decks`, `flashcards`, `flashcard_activity`.

## Getting started

### Prerequisites

- Node.js 18 or newer
- A Supabase project with the tables above, plus the Google and GitHub providers enabled if you want OAuth
- A Groq API key, a TinyMCE API key, and a Twilio account with the WhatsApp sandbox for the Pomodoro alerts

### Setup

```bash
git clone https://github.com/Junaid7200/Quiver.git
cd Quiver
npm install
```

Create a `.env.local` file in the project root with these variables:

```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY=
GROQ_API_KEY=
NEXT_PUBLIC_TINYMCE_API_KEY=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
```

Then start the dev server:

```bash
npm run dev
```

Open http://localhost:3000.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |

## Author

Syed Junaid Jaffery ([@Junaid7200](https://github.com/Junaid7200))
