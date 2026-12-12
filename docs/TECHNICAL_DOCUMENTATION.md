# RescueGrid — Technical documentation

**Team TheResque · BuilderSpace Challenge 2026 (GDG on Campus IST × GDG Islamabad)**

> **Live app:** _added after deploy_ · **API health:** _added after deploy_ · **Repo:** https://github.com/ayeshaaftab-says/rescue-grid-deployed

## 1. Overview

RescueGrid is an AI command centre for flood rescue. People report an emergency by photo, voice note or a live Urdu/English voice call. Gemini turns each report into structured triage. Each location is checked against a satellite flood map. A fixed formula ranks every open incident, and Google OR-Tools routes boats and road teams. Every new report or crew status update re-plans the routes.

The rule: **the AI reads, the code decides.** Gemini parses and explains. It never picks a location, a priority score or a route, so every decision can be audited.

## 2. The problem

In late August and September 2025 the Ravi, Sutlej and Chenab rivers flooded Punjab. On 10 September 2025 Punjab's PDMA reported more than 4,400 villages affected and about 4.29 million people affected. About 2.19 million people were moved to safe places, and at least 76 people had died ([Dawn, 10 Sep 2025](https://www.dawn.com/news/1940955)).

Rescue control rooms receive these emergencies as WhatsApp voice notes, photos and phone calls, mostly in Urdu or Punjabi. The reports:

- **Are unstructured.** Panicked voice notes and photos, not forms.
- **Have no reliable location.** Commanders can't tell which reports are inside the flooded area, and duplicates pile up.
- **Have no shared priority.** A family on a rooftop with children waits behind a report of a wet courtyard.
- **Make plans stale.** Boats are sent blind, and every new call outdates the plan.

## 3. How it works

| Step | What happens | Technology |
|---|---|---|
| 1. Report | Photo, text, voice note, or a live voice conversation. Location comes from GPS, then photo EXIF, then a manual pin. It is never guessed from the image | Gemini multimodal, Gemini Live API |
| 2. Verify | The point is checked against the flood extent (point-in-polygon); nearby buildings are counted | Shapely; Earth Engine Sentinel-1 export (mock layer until run) |
| 3. Prioritise | Gemini extracts structured triage; a fixed Python formula scores it; Gemini writes a one-line English + Urdu rationale | Gemini structured output, Agent Development Kit |
| 4. Dispatch | Vehicle routing with capacities, skills, boat-only access inside the flood and priority-weighted optional stops | Google OR-Tools |
| 5. Re-plan | A new report or team status change re-solves the plan and bumps the plan version | OR-Tools; Firestore listeners or polling |

Priority formula (weights come from `shared/hazards/flood.yaml`):

```
score = 0.35·severity + 0.25·people + 0.20·vulnerable + 0.10·waiting time + 0.10·satellite confirmed
```

## 4. Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (static export), React 19, TypeScript, Tailwind CSS, Leaflet / Google Maps JavaScript API (`@vis.gl/react-google-maps`), Firebase JS SDK |
| Backend | Python 3.11, FastAPI, Uvicorn, Pydantic v2 |
| AI | Gemini API via `google-genai` (AI Studio key), Gemini Live API (ephemeral tokens), Google Agent Development Kit (`google-adk`) |
| Decision code | Google OR-Tools (vehicle routing), Shapely (geospatial checks), deterministic priority formula |
| Geo data | Google Earth Engine (Sentinel-1 SAR, JRC water, SRTM), Google Open Buildings v3 |
| Hosting | Cloud Run (API, min 0 / max 1 instance), Firebase Hosting (website) |
| Live state (optional) | Cloud Firestore, Firebase Anonymous Auth, Firebase Cloud Messaging |
| Contracts | JSON Schema in `shared/schemas/` → generated Pydantic models and TypeScript types |

## 5. Architecture

```
 Victim phone (/report)                         Command centre (/command)          Field team phone (/team?id=)
   photo · text · voice note · Gemini Live          map · ranked list · sitrep          ordered stops · navigate · status
            │                                                ▲                                   ▲     │
            ▼                                                │ Firestore listeners (or polling)  │     │ POST /teams/{id}/status
 ┌──────────────────────── FastAPI on Cloud Run ─────────────┴───────────────────────────────────┴─────▼───┐
 │  ADK CommandAgent (custom BaseAgent, root)                                                               │
 │    1 IntakeAgent   LlmAgent · Gemini multimodal · output_schema = hazard triage schema                   │
 │    2 VerifyAgent   tool verify_location → shapely STRtree point-in-polygon on Sentinel-1 flood extent    │
 │                    + Open Buildings counts within 750 m                                                  │
 │    3 TriageAgent   tool compute_priority (Python) → LlmAgent writes bilingual one-line rationale          │
 │    4 persist + re-rank all open incidents                                                                │
 │    5 DispatchAgent tool solve_dispatch → OR-Tools VRP (capacity, skills, optional nodes, time)           │
 │  SitrepAgent       LlmAgent · bilingual situation report from store stats                                │
 │  Travel matrix: Routes API computeRouteMatrix (cached) · boat legs = haversine/12 km/h · fallback /30    │
 └──────────────┬───────────────────────────────────────────────┬─────────────────────────────────────────┘
                │ firebase-admin                                │ FCM push on changed assignments
                ▼                                               ▼
          Firestore: incidents · teams · assignments · sitreps · meta/plan

 Offline, before the demo:  Earth Engine notebook → geo/exports/flood_extent.geojson + buildings_grid.geojson
```

Full data contracts, solver formulation and API reference: [ARCHITECTURE.md](ARCHITECTURE.md).

## 6. Google technologies

"Live" means switched on in the deployed app today. "Ready" means the code is in the repo and runs on a fallback until a key or setup step is done.

| Google technology | What it powers | Status |
|---|---|---|
| Gemini API (AI Studio key) | Photo / text / voice-note triage into structured JSON; English + Urdu summaries, priority rationale, sitreps | _to confirm after key_ |
| Gemini Live API | Real-time Urdu/English voice intake that calls `create_incident` | _to confirm after key_ |
| Agent Development Kit | CommandAgent orchestrating Intake, Verify, Triage, Dispatch and Sitrep agents | Live (runs in every request) |
| Google OR-Tools | Capacitated, skill-constrained vehicle routing and live re-plans | Live |
| Google AI Studio | Creating the Gemini key and testing the triage prompt | Used (see `docs/evidence/`) |
| Cloud Run | Hosts the API and agents | _after deploy_ |
| Firebase Hosting | Hosts the website | _after deploy_ |
| Earth Engine + Open Buildings | Sentinel-1 flood extent and buildings-at-risk grid | Ready (mock layer in use) |
| Routes API | Road travel-time matrix for the solver | Ready (distance fallback in use) |
| Maps JavaScript API + Maps URLs | Command map; one-tap navigation for crews | Maps URLs live; Maps JS ready (OpenStreetMap in use) |
| Cloud Firestore, Anonymous Auth, Cloud Messaging | Live state for every screen; push to crews | Ready (in-memory store + polling in use) |
| Google Stitch | UI design of the three screens | _screenshot to add_ |

Code locations for each: [GOOGLE_TECH.md](GOOGLE_TECH.md).

## 7. Set up and run locally

Needs Git, Python 3.11+, Node 20+ (Git Bash on Windows). Every key is optional; without keys the app runs on the demo cache and fallbacks.

```bash
git clone https://github.com/ayeshaaftab-says/rescue-grid-deployed rescuegrid
cd rescuegrid
cp .env.example .env            # add GEMINI_API_KEY etc. if you have them
bash scripts/dev_api.sh         # API      → http://localhost:8080/health
bash scripts/dev_web.sh         # website  → http://localhost:3000/command → "Reset demo"
bash scripts/test_api.sh        # 49 tests
services/api/.venv/Scripts/python scripts/demo_replay.py --api http://localhost:8080   # ends with "OK"
```

Check the Gemini key and model IDs with `services/api/.venv/Scripts/python scripts/check_gemini.py`. Model IDs are read only from `.env` (`GEMINI_MODEL`, `GEMINI_LIVE_MODEL`).

## 8. Deploy

1. Create a Firebase project, link it to a Google Cloud Free Trial billing account, and set a $1 budget alert.
2. `gcloud auth login` and `firebase login`.
3. Set the project ID in `.firebaserc`, and `GCP_PROJECT_ID`, `WEB_ORIGIN`, `CORS_ORIGINS` in `.env`.
4. `bash scripts/deploy_all.sh`. It deploys the API to Cloud Run (min 0, max 1 instance), the website to Firebase Hosting, then replays the demo against the live API.

Optional integrations (Maps, Routes, Firestore, push, Earth Engine): [BLOCKERS.md](../BLOCKERS.md).

## 9. Live URLs

| What | URL |
|---|---|
| Command dashboard | https://rescuegrid-32c58.web.app/command/ |
| Report page (phone) | https://rescuegrid-32c58.web.app/report/ |
| Crew page (phone) | https://rescuegrid-32c58.web.app/team/?id=boat-2 |

## 10. Team TheResque

**Credit:** RescueGrid was originally built by **Mohid Fida**, who handed the project to TheResque with permission. TheResque took it over for BuilderSpace 2026: they set it up and tested it, connected Gemini through a key created in Google AI Studio, designed the screens in Google Stitch, and prepared the deployment, documentation and submission.

_Member names and roles to be added._
