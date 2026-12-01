# HeadlineCraft AI
A small writing studio for turning ideas into useful headlines. The interface uses dark glass panels, animated gradients and a custom pointer. Generate, rewrite, compare, save and export headlines.

## Run locally
Requires Node.js 20+, MongoDB (local or Atlas) and a Gemini API key.

1. Run `npm install`.
2. Run `cp .env.example .env` (Windows: `copy .env.example .env`).
3. Generate a secret with `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.
4. Set JWT_SECRET, MONGODB_URI, GEMINI_API_KEY and an available GEMINI_MODEL in .env. Never commit this file.
5. Run `npm start` and open http://localhost:8000.
6. Register, generate headlines and test save, edit, history and export.

## Design and implementation
Plain HTML, CSS and JavaScript keep the frontend easy to understand. Express serves the frontend and API. MongoDB stores accounts and headlines. Passwords are hashed with bcrypt; JWT protects private routes. Gemini requests run on the server. The analyzer uses simple length, keyword and exaggerated-language checks, not measured SEO or engagement performance. The dashboard shows up to 200 recent records. Icons load from a CDN.

## Deployment
Create a Render web service from your GitHub repository. Build command: `npm install`. Start command: `npm start`. Add the environment variables in Render and use an accessible MongoDB Atlas database. Use HTTPS. Check `/api/health` after deployment.

## Limitations
Live Gemini and database testing requires your own credentials. This version uses a lightweight vanilla frontend instead of React, and does not include a separate landing page, industry template library or trend charts. AI output should be reviewed before publishing. AI-assisted source code; review and understand it before submitting.
