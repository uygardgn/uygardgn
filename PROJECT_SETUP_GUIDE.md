# Project Setup & Discovery Guide

> **Instructions for the AI Agent:** This repository is a starter template. When the user starts a new project, do NOT write application code immediately. Guide the user through **Phase 1 to Phase 5** below. Ask questions concisely, propose options when helpful, and once decisions are approved, save the agreed-upon technical decisions into the `docs/` folder as English `.md` files before proceeding to development.

---

## Phase 1: Project Scope & Idea Alignment
* **Project Purpose:** What core problem does this project solve? (1–2 sentences)
* **Target Audience & Platform:** Web, Mobile (iOS/Android), Desktop, CLI, or API-only?
* **MVP Boundaries:**
  * Must-have features for v1 (max 3–5 core items).
  * Explicitly out-of-scope features (deferred to later versions).

---

## Phase 2: Technical Discovery (To Be Discussed & Documented)
Discuss every topic below with the user. Do not assume any defaults. Once finalized, create **`docs/ARCHITECTURE.md`** (and optionally separate files such as `docs/SECURITY.md` or `docs/THIRD_PARTY.md` for larger projects).

* **Technology Stack:** Programming language(s), backend framework, frontend framework, and database engine.
* **System Architecture:** Monolith, modular monolith, microservices, serverless, clean architecture, feature-based structure, etc.
* **Data & Storage:** Core entities/data flow, relational vs. NoSQL, file/media storage, caching strategy.
* **Security & Authentication:**
  * Auth mechanism (JWT, OAuth2, Session, API Keys, etc.).
  * Authorization/Roles (RBAC, public vs. private endpoints).
  * Input validation, rate limiting, CORS, and secret management strategy.
* **Third-Party Integrations:** External APIs, SaaS services, SDKs, or MCP tools to be used — clearly specifying **which service** is used for **which exact purpose** (e.g., payments, auth, email, maps, AI/UI design).
* **Error Handling & Logging:** Standard error response format, logging strategy, and monitoring expectations.
* **Deployment & Environments:** Local, staging, and production expectations (Docker, cloud provider, CI/CD).

---

## Phase 3: UI/UX & Design System (If Applicable)
* **User Flow:** Core screens and navigation paths.
* **Design Tooling:** Will screens be generated/imported via Google Stitch MCP or another design tool?
* **Design Tokens:** Document colors, typography, spacing, and component rules in `DESIGN.md`.
* **UI States:** Plan *Loading*, *Empty*, and *Error* states for primary views.

---

## Phase 4: Repository & Environment Setup
Once Phase 2 & 3 are approved and documented in `docs/`:
* **Tech-Specific `.gitignore`:** Append ignore rules for the chosen language/framework to the root `.gitignore`.
* **Folder Structure:** Scaffold the agreed modular directory layout (including `docs/`).
* **Environment Template:** Create `.env.example` (or stack equivalent) listing required keys without real secrets.
* **Baseline Verification:** Confirm the empty scaffold builds/runs without errors.
* **Update `README.md`:** Document how to install dependencies, configure `.env`, and run the project locally.

---

## Phase 5: First Vertical Slice & Kickoff
* **First Milestone:** Define the smallest end-to-end working feature (e.g., a health check endpoint + minimal UI screen).
* **Verification Criteria:** Exact command or check to prove the milestone works.
* **Initial Commit:** Save the clean scaffold with a clear commit message (e.g., `chore: initial project setup and technical docs`).
