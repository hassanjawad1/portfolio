# Jawad Ahmed — Portfolio

Multi-page static site. No build step required.

## Pages
- `index.html` — Home
- `work.html` — Projects, hackathons, full experience timeline
- `research.html` — Publications
- `about.html` — Bio, skills, education, leadership
- `contact.html` — Contact info + message form (opens email client)

## Before you deploy

1. **Add your photo**: drop a photo file into `images/` named exactly `profile.jpg`
   (or edit the `src="images/profile.jpg"` in `index.html` and `about.html` if you
   use a different name/format). Until it's added, a styled "JA" placeholder shows
   automatically — the site won't break either way.

2. **Update placeholder links**: search each HTML file for `https://www.linkedin.com/`
   and `https://github.com/` and replace with your real profile URLs. The two
   project "GitHub ↗" links on `work.html` for the translator/chatbot/recommender/
   summarizer projects are also placeholders — point them at the real repos if you
   have them public.

3. **Research paper #3** (book chapter) has no link yet since it's under review —
   the site already labels it "Under Review — Not Yet Published." Add the link
   in `research.html` once it's out.

## Deploy to Vercel

Easiest path — no CLI needed:
1. Go to vercel.com → **Add New Project** → **Deploy** (drag and drop this whole folder)
2. Vercel auto-detects it as a static site — no framework/build settings needed
3. Done — you'll get a live URL immediately

Or with the CLI, from inside this folder:
```
npm i -g vercel
vercel
```
