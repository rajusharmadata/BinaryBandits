# BinaryBandits

Team portfolio site for BinaryBandits — Home, About (team), Services, Work
(hackathon experience), Contact and an auth form page, built with React and
Vite and deployed on Vercel.

**Live:** https://binary-bandits-teal.vercel.app

## 🛠️ Tech Stack

- **Frontend:** React 19, Vite 6, React Router 7
- **Styling:** Tailwind CSS 4
- **Animation:** Framer Motion
- **Forms/Email:** EmailJS (`@emailjs/browser`) for the contact form
- **Analytics:** Vercel Analytics
- **Deployment:** Vercel (SPA rewrite in `vercel.json`)

## 🚀 Getting Started

```bash
npm install
npm run dev
```

Other scripts:

```bash
npm run build    # production build into dist/
npm run preview  # preview the production build locally
npm run lint     # ESLint
```

## 🔧 Environment (optional)

The contact form uses EmailJS public client IDs. They can be overridden with
environment variables — copy `.env.example` to `.env` and fill in:

- `VITE_EMAILJS_SERVICE_ID`
- `VITE_EMAILJS_TEMPLATE_ID`
- `VITE_EMAILJS_PUBLIC_KEY`

If these are not set, the app falls back to the IDs already in the code, so
the form works out of the box. On Vercel, set them under
Project Settings → Environment Variables if you want to change accounts
without a code change.

## ☁️ Deployment

Deployed on Vercel from the repository root:

- **Framework preset:** Vite
- **Build command:** `npm run build`
- **Output directory:** `dist`
- `vercel.json` rewrites all routes to `index.html` so React Router
  deep links (e.g. `/about`, `/work`) work on refresh.

## 👤 Author

**Raju Sharma** — B.Tech CSE '27, Delhi, India

- LinkedIn: [linkedin.com/in/rajukumarlinkd](https://www.linkedin.com/in/rajukumarlinkd)
- Portfolio: [devraju.netlify.app](https://devraju.netlify.app)
- GitHub: [@rajusharmadata](https://github.com/rajusharmadata)
