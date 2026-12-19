# Dream Book

**Turn spoken stories into illustrated, narrated books.**

Dream Book lets anyone tell a story out loud and get back a finished picture book: transcribed, structured into pages, illustrated, and read aloud. Readers can also talk with the book in a live voice conversation.

**Live demo:** https://svelte-dream-book.vercel.app

---

## Features

- **Voice to text:** speak a story and it is transcribed with Deepgram, with an editable review step before anything is generated.
- **Story structuring:** Claude turns the transcript into a paginated book.
- **AI illustrations:** an illustration is generated for each page.
- **Per-page narration:** every page can be read aloud, with an auto-play mode.
- **Voice conversation mode:** ask questions about the story and talk to the book in real time.
- **Passwordless sign-in:** one-time email code authentication.
- **Secure by default:** row-level security on all user data in Postgres.

## Tech Stack

| Layer | Technology |
|---|---|
| Web frontend | SvelteKit (Svelte 5), TypeScript, Tailwind CSS 4, Vite |
| Mobile frontend | Flutter (Dart) |
| Backend | Supabase: Postgres, Auth, Storage, Row Level Security |
| Serverless | Supabase Edge Functions (Deno, TypeScript) |
| AI | Anthropic Claude (story composition), Deepgram (speech-to-text, narration, voice agent), Midjourney (illustrations) |
| Hosting | Vercel (`@sveltejs/adapter-vercel`) |
| Monitoring | Sentry |

## Architecture

```
Browser (SvelteKit SPA)
   |
   |-- Supabase Auth (email OTP)
   |-- Supabase Postgres + Storage (RLS-protected)
   |-- Supabase Edge Functions
         |-- transcribe              Deepgram speech-to-text
         |-- compose-story           Claude structures the story into pages
         |-- generate-illustration   page illustrations
         |-- generate-texture        visual textures
         |-- generate-audio          per-page narration
         |-- voice-agent-token       short-lived token for voice chat
         |-- auth-send-email         custom auth email hook
```

## Repository Structure

```
svelte_dream_book/    SvelteKit web app (deployed)
dream_book/           Flutter app
supabase/             Migrations and Edge Functions
ts_web_research/      TypeScript research helpers
midjourney_helpers/   Illustration helpers
tools/                Developer tooling
docs/                 Documentation
```

## Getting Started

### Prerequisites

- Node.js 20, 22 or 24
- pnpm
- A Supabase project
- Supabase CLI (`npx supabase`)

### Run the web app

```bash
cd svelte_dream_book
cp .env.example .env
pnpm install
pnpm dev
```

Required environment variables (public, safe for the browser):

```
PUBLIC_SUPABASE_URL=https://<your-project-ref>.supabase.co
PUBLIC_SUPABASE_ANON_KEY=<your-anon-key>
```

### Set up the backend

```bash
npx supabase login
npx supabase link --project-ref <your-project-ref>
npx supabase db push --remote
npx supabase functions deploy
```

Set the Edge Function secrets:

```bash
npx supabase secrets set \
  ANTHROPIC_API_KEY=... \
  DEEPGRAM_KEY=... \
  --project-ref <your-project-ref>
```

| Secret | Used for |
|---|---|
| `ANTHROPIC_API_KEY` | Story composition |
| `DEEPGRAM_KEY` | Transcription, narration, voice chat (needs permission to create temporary keys) |
| `SEND_EMAIL_HOOK_SECRET` | Custom auth email hook (optional) |
| `SENTRY_DSN` | Error tracking (optional) |

Under **Authentication**, set the Site URL and Redirect URLs to your deployed domain, and configure an email template that includes `{{ .Token }}` so users receive the one-time code.

### Deploy

Deploy `svelte_dream_book` to Vercel and set `PUBLIC_SUPABASE_URL` and `PUBLIC_SUPABASE_ANON_KEY` in the project's environment variables. These are baked in at build time, so redeploy after changing them.

More details are in [DEVELOPMENT.md](DEVELOPMENT.md).

## Security Notes

- Only the public anon key is used in the client. Access is restricted by Row Level Security.
- Service-role and third-party API keys live only in Supabase secrets, never in the repository.

