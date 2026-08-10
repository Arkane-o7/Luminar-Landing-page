# Zyntrax Vault Landing Page

![HTML](https://img.shields.io/badge/HTML5-single_page-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-animated_background-000000?logo=threedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-waitlist-FFCA28?logo=firebase&logoColor=black)

A cinematic single-page launch concept for Zyntrax Vault, an AI-trading product. It combines a responsive glassmorphism layout, a Three.js particle background, and a Firebase-backed early-access form without a local build system.

> The repository name is historical; the page itself is branded as **Zyntrax Vault**.

## Page flow

```mermaid
flowchart LR
    V["Visitor"] --> PAGE["Static landing page"]
    PAGE --> THREE["Three.js background"]
    PAGE --> FORM["Early-access form"]
    FORM --> AUTH["Firebase custom or anonymous auth"]
    AUTH --> DB[("Firestore waitlist")]
    DB --> RESULT["Inline success or error message"]
```

## Features

- responsive product hero and benefits grid;
- fixed animated 3D canvas rendered with Three.js;
- translucent cards and responsive Tailwind styling;
- client-side email validation;
- custom-token or anonymous Firebase authentication;
- Firestore persistence for early-access submissions.

## Run locally

Because the page uses JavaScript modules, serve it over HTTP instead of opening it directly:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Firebase integration

The original host environment injects three globals before the module runs:

- `__firebase_config` — serialized Firebase web configuration;
- `__initial_auth_token` — optional custom authentication token;
- `__app_id` — namespace used in the Firestore collection path.

Without valid Firebase configuration, the page renders but waitlist submission cannot initialize. For a conventional deployment, replace the injected-global approach with environment-specific configuration supplied by the hosting platform.

Waitlist entries are stored beneath `artifacts/{appId}/public/data/early_access_emails`. Review Firestore rules, consent language, retention, and duplicate handling before collecting real addresses.

## Deployment

The repository can be hosted on any static platform. No build command is required; publish `index.html` as the site root and provide the required Firebase configuration at runtime.

## Status

Marketing prototype. Product claims and trading functionality are presentation content only; this repository does not contain a trading engine, predictive model, or financial backend.
