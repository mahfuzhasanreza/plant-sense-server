<div align="center">

# PlantSense — REST API

**Express + MongoDB API that stores and serves plant disease detection results**

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](https://expressjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/atlas)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?logo=vercel&logoColor=white)](https://vercel.com)

[Live API](https://plant-disease-detection-server-one.vercel.app/diseases) · [Live site](https://yourplantsense.vercel.app) · [Demo video](https://youtu.be/vgtTrY1KByk) · [Project page](https://www.mahfuzhasanreza.dev/projects/plantsense)

</div>

---

## Table of contents

- [Overview](#overview)
- [Where this fits](#where-this-fits)
- [Request flow](#request-flow)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [API reference](#api-reference)
- [Data model](#data-model)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Known limitations](#known-limitations)
- [Related repositories](#related-repositories)
- [Team](#team)
- [License](#license)

## Overview

PlantSense is a low-cost IoT system that photographs a plant leaf, classifies its disease with a ResNet50 model, shows the result on the device, and records every scan in the cloud.

This repository is the **cloud API**. The Raspberry Pi 5 inference server posts each detection here, the API stores it in MongoDB Atlas, and the React dashboard reads the records back.

## Where this fits

```mermaid
flowchart LR
    CAM["ESP32-CAM"] -- "JPEG over UART" --> HUB["ESP32 hub"]
    HUB -- "HTTP upload" --> PI["Raspberry Pi 5<br/>FastAPI + TFLite"]
    PI -- "POST /diseases" --> API["<b>Express API</b><br/>(this repo, Vercel)"]
    API <-->|read / write| DB[("MongoDB Atlas<br/>plantDiseaseDB.diseases")]
    WEB["React dashboard"] -- "GET /diseases" --> API

    style API fill:#16a34a,color:#fff,stroke:#15803d
```

## Request flow

```mermaid
sequenceDiagram
    autonumber
    participant Pi as Raspberry Pi 5
    participant API as Express API
    participant DB as MongoDB Atlas
    participant Web as React dashboard

    Pi->>API: POST /diseases {plantType, diseaseType, treatment, confidence}
    API->>API: Validate fields, trim strings, add timestamps
    API->>DB: insertOne(document)
    DB-->>API: insertedId
    API-->>Pi: 201 Created {success, data}

    loop Every 30 seconds
        Web->>API: GET /diseases
        API->>DB: find({})
        DB-->>API: records
        API-->>Web: 200 OK {success, count, data}
    end
```

## Tech stack

| Concern | Tool |
| --- | --- |
| Runtime | Node.js |
| Web framework | Express 4 |
| Database | MongoDB Atlas (official `mongodb` driver 5, Stable API v1) |
| Middleware | `cors`, `express.json()` |
| Config | `dotenv` |
| Hosting | Vercel (`@vercel/node`) |

## Getting started

### Prerequisites

- Node.js 18 or later
- A MongoDB Atlas cluster and a database user

### Install and run

```bash
git clone https://github.com/mahfuzhasanreza/plant-sense-server.git
cd plant-sense-server
npm install
# create .env (see Environment variables below)
node index.js
```

For auto-reload during development:

```bash
npx nodemon index.js
```

The server listens on `http://localhost:5000` unless `PORT` is set.

> **Note:** `package.json` currently points `main`, `start` and `dev` at `server.js`, but the entry file is `index.js`. Run `node index.js` directly, or update the scripts to use `index.js`.

### Load sample data

[`test-data.json`](test-data.json) holds sample records for tomato and potato. Load them with the bulk endpoint:

```bash
curl -X POST http://localhost:5000/diseases/bulk \
  -H "Content-Type: application/json" \
  -d @test-data.json
```

## Environment variables

Create a `.env` file in the project root:

```env
DB_USER=your_mongodb_username
DB_PASS=your_mongodb_password
PORT=5000
```

| Variable | Required | Description |
| --- | --- | --- |
| `DB_USER` | Yes | MongoDB Atlas database user |
| `DB_PASS` | Yes | Password for that user |
| `PORT` | No | Port to listen on (default `5000`) |

The connection string targets the `cluster0.nz6fjje.mongodb.net` cluster, database `plantDiseaseDB`, collection `diseases`. To use another cluster, edit `uri` in `index.js`.

## API reference

Base URL (production): `https://plant-disease-detection-server-one.vercel.app`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Health check |
| `POST` | `/diseases` | Store one detection |
| `POST` | `/diseases/bulk` | Store many detections |
| `GET` | `/diseases` | List all detections |
| `GET` | `/diseases/plant/:plantType` | List detections for one plant (case-insensitive exact match) |
| `GET` | `/diseases/search?plantType=&diseaseType=` | Search by plant and/or disease (case-insensitive partial match) |

Every JSON response has a `success` boolean and a `message`. Errors return `400` (validation) or `500` (database) with `success: false`.

### `GET /`

```text
Plant Disease Server is running! 🚀
```

### `POST /diseases`

All four fields are required.

```bash
curl -X POST https://plant-disease-detection-server-one.vercel.app/diseases \
  -H "Content-Type: application/json" \
  -d '{"plantType":"Tomato","diseaseType":"Early Blight","treatment":"Apply fungicide spray. Remove affected leaves.","confidence":"87%"}'
```

`201 Created`

```json
{
  "success": true,
  "message": "Disease data stored successfully",
  "data": {
    "id": "507f1f77bcf86cd799439011",
    "plantType": "Tomato",
    "diseaseType": "Early Blight",
    "treatment": "Apply fungicide spray. Remove affected leaves.",
    "confidence": "92%",
    "createdAt": "2025-10-20T10:30:00.000Z",
    "updatedAt": "2025-10-20T10:30:00.000Z"
  }
}
```

### `POST /diseases/bulk`

```json
{
  "diseases": [
    { "plantType": "Tomato", "diseaseType": "Healthy", "treatment": "Plant looks healthy!", "confidence": "95%" },
    { "plantType": "Potato", "diseaseType": "Late Blight", "treatment": "Remove infected areas.", "confidence": "89%" }
  ]
}
```

`201 Created`

```json
{
  "success": true,
  "message": "2 disease records stored successfully",
  "insertedCount": 2,
  "insertedIds": { "0": "…", "1": "…" }
}
```

### `GET /diseases`

```json
{
  "success": true,
  "message": "Disease data retrieved successfully",
  "count": 31,
  "data": [ { "_id": "…", "plantType": "…", "diseaseType": "…", "treatment": "…", "confidence": "95%", "createdAt": "…", "updatedAt": "…" } ]
}
```

### `GET /diseases/plant/:plantType`

```bash
curl https://plant-disease-detection-server-one.vercel.app/diseases/plant/Tomato
```

Returns the same shape as `GET /diseases`, plus `plantType`.

### `GET /diseases/search`

At least one of `plantType` or `diseaseType` is required.

```bash
curl "https://plant-disease-detection-server-one.vercel.app/diseases/search?plantType=Tomato&diseaseType=Blight"
```

Returns the same shape as `GET /diseases`, plus `searchParams`.

## Data model

Collection `plantDiseaseDB.diseases`:

| Field | Type | Notes |
| --- | --- | --- |
| `_id` | ObjectId | Set by MongoDB |
| `plantType` | string | Trimmed |
| `diseaseType` | string | Trimmed; `Healthy` marks a healthy leaf |
| `treatment` | string | Trimmed |
| `confidence` | string | Percentage, e.g. `"92%"`; a `%` is appended if missing |
| `createdAt` | Date | Set on insert |
| `updatedAt` | Date | Set on insert |

## Deployment

The project deploys to Vercel as a single serverless function; [`vercel.json`](vercel.json) routes every path and method to `index.js`.

```bash
npm i -g vercel
vercel          # preview
vercel --prod   # production
```

Set `DB_USER` and `DB_PASS` under **Project → Settings → Environment Variables**, and allow Vercel's IP range (or `0.0.0.0/0`) in the Atlas network access list.

## Project structure

```
plant-sense-server/
├── index.js          # Express app, MongoDB client, all routes
├── vercel.json       # Vercel build and routing
├── test-data.json    # Sample records for /diseases/bulk
├── package.json
└── .env              # Local secrets (git-ignored)
```

## Known limitations

- `POST /diseases` replaces the submitted `confidence` with a random value between 80% and 99%. This was added for demo purposes; remove it in `index.js` to store the model's real confidence.
- There is no authentication; anyone with the URL can write records.
- `plantType` and `diseaseType` are passed to MongoDB as regular expressions without escaping.

## Related repositories

| Repository | Description |
| --- | --- |
| [plant-sense-client](https://github.com/mahfuzhasanreza/plant-sense-client) | React web dashboard |
| [plant-sense-server](https://github.com/mahfuzhasanreza/plant-sense-server) | Express + MongoDB REST API (this repo) |
| [plant-sense-esp32-modules](https://github.com/mahfuzhasanreza/plant-sense-esp32-modules) | ESP32-CAM and ESP32 hub firmware, Raspberry Pi 5 inference server |
| [plant-sense-resnet50](https://github.com/mahfuzhasanreza/plant-sense-resnet50) | ResNet50 training notebook and TFLite model |

## Team

| Name | Role |
| --- | --- |
| **Mahfuz Hasan Reza** | ESP32 and web developer: ESP32-CAM and hub firmware, React dashboard, Express API, project workflow, documentation |
| **Provat Kundu** | ML model developer: trained ResNet50 on PlantVillage and exported it to TFLite |
| **Sumaiya Supti** | Researcher and Raspberry Pi developer |
| **Fahmida** | Hardware specialist: component setup and interfacing |
| **Zareen** | Researcher and Raspberry Pi developer, system testing |

Supervised by **Sidratul Tanzila Tasmi**.

## License

ISC (as declared in `package.json`).
