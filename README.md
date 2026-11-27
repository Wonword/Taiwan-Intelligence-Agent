# Taiwan Intelligence Agent

A teaching tool that tracks Taiwan and cross-Strait relations for European business managers and supply chain directors.

The app asks Gemini, with Google Search grounding, to research recent developments in the region. Each briefing keeps fact, analysis and speculation apart. It rates five escalation pillars and computes an escalation risk index in application code. It then explains what the developments mean for semiconductor supply (TSMC, ASML, chip packaging), for shipping through the Taiwan Strait and for trade restrictions.

---

## Features

### 1. Fact, analysis and speculation kept apart

- FACT covers physical actions, policies and official statements, each attributed to its source. A statement proves that the actor said it. It does not prove that the content is true.
- ANALYSIS covers what the facts mean for European companies: semiconductor lead times, export controls, shipping diversions and sanctions.
- SPECULATION covers possible scenarios and escalation paths. The app labels them so readers do not mistake them for facts.

### 2. Escalation risk index

The app computes the index in its own code, not in the model. It weights five pillars:

| Pillar | Weight |
|---|---|
| Military | 30% |
| Political | 20% |
| Diplomatic | 20% |
| Economic | 20% |
| Technological | 10% |

Each pillar gets a rating from 0 to 4:

- `0`: routine activity, or evidence of de-escalation
- `1`: limited increase in tension
- `2`: sustained tension with real consequences
- `3`: major deterioration or confrontation
- `4`: acute crisis or direct escalation

The formula is `sum(weight × rating) / 4`, which gives a score from 0 to 100.

If the evidence cannot support a rating for one pillar, the app shows "Insufficient evidence for a complete index". It does not replace the missing rating with zero.

The score is labeled "Escalation risk index". It is not a probability of war, and the app never calls it one.

### 3. Strategic importance score (0 to 100)

- `0–24`: limited consequences for the user
- `25–49`: real consequences, limited to one place or sector
- `50–74`: large consequences for a region or a sector
- `75–100`: possible international or system-wide consequences

### 4. Two kinds of confidence

The app rates two things separately. The first is how sure it is that an event happened, based on the quality of the evidence and independent confirmation. The second is how sure it is about the consequences, which depends on how fast the situation is changing.

### 5. Search grounding and citations

The server calls the Gemini API through `@google/genai` with `googleSearch` grounding turned on. Each claim links to its source, and the app shows the search queries it ran.

### 6. Summary and download

Each briefing ends with a short summary for executives. The summary lists three indicators to watch next, the consequences for semiconductor supply and trade, and the main open questions. The "Download Briefing" button saves the briefing as a Markdown file (`.md`).

### 7. Analysis of a single event or article

Users can describe an event or paste a news excerpt. The app treats the text as unverified until search results confirm it.

### 8. Follow-up questions

Users can ask further questions, for example about a European supply chain or about regulatory exposure.

---

## Technical architecture

- Frontend: React 19, TypeScript, Tailwind CSS, Lucide icons and Vite.
- Backend:
  - `server.ts` is an Express server for local development and container runs.
  - `api/analyze.ts` is the Vercel serverless function. It holds the analysis logic, the scoring and the type definitions.
- Credentials:
  - The Gemini API key (`GEMINI_API_KEY`) and the model name (`GEMINI_MODEL`) stay on the server.
  - The browser calls only `POST /api/analyze`.

---

## Environment variables

Copy `.env.example` to `.env`:

```bash
cp .env.example .env
```

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Google Gemini API key, set in AI Studio Secrets or in the environment. |
| `GEMINI_MODEL` | No | Model name. The default is `gemini-3.8-flash`. |
| `APP_URL` | No | Public URL of the deployment. AI Studio sets it for you. |

---

## Local development

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm run dev
```

The server starts on `http://localhost:3000`. Express handles `/api/analyze` and serves the frontend through the Vite middleware.

### 3. Type check and build

```bash
# Type check without writing files
npm run lint

# Production build, written to dist/
npm run build
```

---

## Deploy to GitHub and Vercel

### 1. Export to GitHub

1. In Google AI Studio Build, click **Export to GitHub**.
2. Choose a repository or create a new one.

### 2. Deploy on Vercel

1. Log in to [Vercel](https://vercel.com) and click **Add New Project**.
2. Import the GitHub repository.
3. Use these project settings:
   - Framework preset: `Vite`
   - Build command: `npm run build`
   - Output directory: `dist`
   - Install command: `npm install`. The repository includes an `.npmrc` file with `legacy-peer-deps=true`, which avoids peer dependency errors in recent npm versions.
4. Add the environment variables in the Vercel dashboard:
   - `GEMINI_API_KEY`: your Google Gemini API key.
   - `GEMINI_MODEL`: `gemini-3.8-flash`, or another supported Gemini model.
5. Click **Deploy**. Vercel builds the frontend into `dist` and serves `api/analyze.ts` as a serverless function.

---

## Status

- Frontend: `npm run build` completes and writes the static files to `dist/`.
- API: `api/analyze.ts` on Vercel and `server.ts` locally both answer `POST /api/analyze`.
- Search grounding needs a `GEMINI_API_KEY` with access to Gemini 3 models (`gemini-3.8-flash`). AI Studio reads the key from its Secrets panel. On Vercel, add it under Environment Variables.

---

## Limitations

1. The app does not monitor continuously. It writes a briefing only when a user asks for one, and nothing runs in the background.
2. Coverage depends on what Google Search has indexed. Military movements may appear only after a press release or an official confirmation.
3. The app is for teaching and for scenario planning by executives. It does not replace government intelligence or legal and compliance advice.
