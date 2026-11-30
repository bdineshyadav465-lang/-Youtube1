# Youtube – Video Sharing Platform

An internship learning project for a video-sharing application. The repository contains a Next.js/React/TypeScript frontend and an Express/MongoDB backend.

> Project name: **Youtube**. This is an independent educational project and is not affiliated with YouTube or Google.

## Repository structure

```text
Youtube/
├── yourtube/       # Next.js frontend (Vercel Root Directory)
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── .env.example
├── server/         # Express API (Render Root Directory)
│   ├── Modals/
│   ├── controllers/
│   ├── routes/
│   ├── filehelper/
│   ├── index.js
│   └── .env.example
├── docs/           # Internship report and deployment notes
└── .gitignore
```

## Requirements

- Node.js 20 LTS or newer
- npm
- MongoDB Atlas account for hosted database
- Firebase project for Google authentication (configure your own Firebase web app)

## Run frontend locally

```bash
cd yourtube
npm install
```

Copy `.env.example` to `.env.local`, then set `BACKEND_URL` to `http://localhost:5000`.

```bash
npm run dev
```

Open http://localhost:3000.

Production build check:

```bash
npm run build
npm start
```

The frontend uses Next.js **15.5.29** rather than the vulnerable 15.3.3 version shown in the earlier deployment log. The Next.js dependency is pinned to **15.5.29**, the patched 15.5 release identified in the November 3, 2026 security update. Run `npm install` after extracting this project to create a fresh lockfile, then run `npm list next` and `npm run build` before deployment.

## Run backend locally

```bash
cd server
npm install
```

Copy `.env.example` to `.env` and replace the MongoDB connection string with your own credentials.

```bash
npm run dev
```

The API health endpoint is http://localhost:5000/.

## Deploy frontend to Vercel

1. Push the contents of this `Youtube` folder to the root of a GitHub repository.
2. In Vercel choose **Add New → Project** and import that repository.
3. Set **Root Directory** to `yourtube` (not `.` and not `server`).
4. Framework Preset: **Next.js**.
5. Build Command: `npm run build`.
6. Install Command: `npm install`.
7. Leave Output Directory at its default.
8. Add environment variable `BACKEND_URL` with the deployed backend URL, for example `https://yourtube-api.onrender.com`.
9. Add the Firebase web-app configuration as required by `src/lib/firebase.js` if you replace the current sample configuration with environment variables.
10. Deploy.

## Deploy backend to Render

1. Create a Web Service and connect the same GitHub repository.
2. Set **Root Directory** to `server`.
3. Build Command: `npm install`.
4. Start Command: `npm start`.
5. Add `DB_URL` using your MongoDB Atlas connection string.
6. Add `CLIENT_URL` using your Vercel deployment URL.
7. Add `PORT` only if required by the host; Express already falls back to 5000 and Render supplies its own port.
8. Deploy and visit the service root `/` to check the API health response.

## Important deployment limitations

- The backend's current video uploader uses local disk storage through Multer. Local files on many hosted services are ephemeral; production video uploads need persistent object storage such as Firebase Storage or another compatible storage provider.
- Configure MongoDB Atlas network access and database credentials carefully. Do not commit `.env` files or credentials to GitHub.
- Configure Firebase Authentication's authorized domains to include your deployed Vercel domain.
- Configure CORS for only the frontend domains you trust before production. The current backend CORS setup is permissive and should be tightened for a public production deployment.
- The app includes the pages/components present in the source repository. Redux is part of the requested learning roadmap but is not currently integrated into the application.
- Test authentication, uploads, likes/dislikes, comments, history and Watch Later after connecting your own services. Do not claim a feature is production-ready until it has been tested end-to-end.

## Learning topics represented

HTML foundations; CSS foundations and modern layouts; CSS Grid and animation; JavaScript basics; React basics; Redux overview; Next.js with TypeScript; navigation; homepage; video page; history; liked and Watch Later pages; channel page/dialogue; search; backend setup; user, channel and video data models; Firebase integration; video API; likes/dislikes; comments; deployment.
