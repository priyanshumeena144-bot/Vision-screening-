# CogniHab Vision Screening

CogniHab is a pediatric vision screening project that combines a Unity application, an AI interpretation service, and a web dashboard. It is designed to support screening workflows and explain results to families; it does not diagnose eye conditions.

## Project components

- **Unity application** — The Unity project is in the repository root (`Assets/`, `Packages/`, and `ProjectSettings/`). The main screening scene is `Assets/VisionScreening.unity`.
- **Starter kit and implementation notes** — `kit/README.md` describes the screening modules, Unity setup, and integration plan.
- **Web frontend** — React and Vite app in `kit/Frontend/`.
- **AI Vision Engine** — Express service in `kit/Backend/` that accepts screening results and returns a structured interpretation.
- **AI contract** — `kit/docs/AI_JSON_Contract.md` describes the request and response exchanged between Unity and the backend.

## Requirements

- Unity **2022.3.62f1** (or a compatible Unity 2022.3 release)
- Node.js and npm
- An Anthropic API key to use the AI interpretation service

## Run the web frontend

```bash
cd kit/Frontend
npm install
npm run dev
```

Vite prints the local development URL in the terminal. Configure the frontend API services in `src/services/` for the backend environment you intend to use.

## Run the AI backend

```bash
cd kit/Backend
npm install
```

Create a `.env` file in `kit/Backend/` with your API key:

```env
ANTHROPIC_API_KEY=your_api_key_here
```

Then start the service:

```bash
npm start
```

The backend listens on port `8787` by default. Keep API keys in `.env`; do not commit secrets. See `kit/Backend/.env.example` for the expected environment variables.

## Open the Unity project

Open this repository's root folder in Unity Hub and select the project version above. For the screening modules and scene wiring instructions, see [`kit/README.md`](kit/README.md). The AI request and response schema is in [`kit/docs/AI_JSON_Contract.md`](kit/docs/AI_JSON_Contract.md).

## Screening safety

This project provides screening support, not a medical diagnosis. Borderline, unreliable, or unavailable results should be reviewed by an eye care professional. Preserve the fail-safe behavior described in the AI contract: service or parsing failures must not silently return a reassuring result.

## License

No license file is currently included. Contact the repository owner before redistributing or reusing this project.
