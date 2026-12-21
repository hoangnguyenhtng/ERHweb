# EHR Web Application Prototype

Web application coursework with separate EHR backend and React/Vite frontend directories.

**Repository:** `ehr-web-app`  
**Technology:** Node.js, Express, Mongoose, JWT, React, Vite, Material UI  
**Visibility:** Public  

**Project status:** Prototype; do not use it as a production clinical system.

## Scope and learning outcomes

- Separate React/Vite frontend and Node/Express backend; data model files and authentication-related dependencies.

## Project workflow

React client → Express API → data models/persistence; authentication/encryption-related modules are present.

## Repository structure

- [`EHR/backend`](EHR/backend)
- [`EHR/frontend`](EHR/frontend)

## Getting started

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Inspect backend configuration independently. To start the frontend in a local development environment:

```bash
cd EHR/frontend
npm install
npm run dev
```

### Backend (separate terminal)

The backend uses Express and Mongoose. Inspect `EHR/backend/index.js`, configure a disposable test database and use test-only authentication values.

```bash
cd EHR/backend
npm ci
npm start
```

Use the frontend commands above in a separate terminal; `npm run build` and `npm run lint` are declared in its manifest. Do not rely on tracked `node_modules`. The backend test script is a placeholder, not a passing test suite.

## Maintenance and limitations

Only use fictional records in development; do not commit or use patient data. Express and Mongoose are confirmed in the backend manifest; integration was not tested.

## Verification checklist

Use an isolated mock database, inspect configuration and launch local services; test authentication, input validation and unavailable API states. Not assessed for clinical use.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
