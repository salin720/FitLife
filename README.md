# FitLife

FitLife is a cross-platform, AI-assisted personal wellness platform for desktop, Android, and iOS.

> **Project status:** Repository initialized with product requirements and agent guidance. Application code has not yet been scaffolded. Do not claim features are implemented until they exist and pass verification.

## Product direction

FitLife brings everyday wellness tools into one calm, accessible experience:
- AI wellness assistant for general educational guidance and navigation across the app.
- Exercise Studio with optional camera-assisted movement/posture feedback.
- Yoga & Mobility, Meditation, and Breathing Studio.
- Nutrition preferences, recipe discovery, and careful ingredient filtering.
- Daily planner, reminders, activity history, and progress views.
- Profile, settings, and privacy controls.

## Target platforms

- Responsive web application for desktop and mobile browsers.
- Android and iOS applications.
- Shared backend APIs and domain logic where appropriate.

## Proposed technology direction

- Web: React + TypeScript.
- Mobile: React Native + Expo + TypeScript.
- Backend: Node.js + Express + TypeScript.
- Database: MongoDB.
- Pose/movement foundation: MediaPipe pose estimation with transparent, testable joint-angle and movement-sequence processing.
- AI integration: provider-agnostic service layer; do not hard-code secrets or tie core business logic to one model vendor.

These are proposed defaults, not a reason to force incompatible dependencies into an existing codebase. Inspect the repository and report the current state before scaffolding.

## Product modules

1. Onboarding and profile
2. Home dashboard
3. AI wellness assistant
4. Exercise Studio
5. Yoga & Mobility
6. Meditation
7. Breathing Studio
8. Nutrition preferences
9. Recipe Explorer
10. Daily planner and reminders
11. Activity history and progress
12. Settings, privacy, and permissions

## Design system

Use a clean, premium, welcoming, spacious visual language. Avoid crowded dashboards, excessive cards, heavy gradients, and unnecessary decoration.

| Token | Value | Intended use |
|---|---|---|
| Forest green | `#193B35` | Primary brand, navigation, key actions |
| Sage | `#A6B9A1` | Secondary surfaces and supportive accents |
| Warm ivory | `#F4F1E8` | Main warm background |
| Soft amber | `#D8A46B` | Restrained highlights |
| Charcoal | `#303936` | Primary text |

Design mobile-first for essential flows, then adapt thoughtfully to tablet and desktop. Keep typography readable, touch targets comfortable, and layouts accessible.

## Safety, privacy, and trust

- FitLife is a wellness support tool, not a medical service. It must not diagnose conditions, prescribe treatment, or replace a qualified professional.
- Keep exercise guidance age-appropriate and supportive. Never encourage extreme exercise, restrictive eating, rapid weight change, or appearance-based goals.
- Do not provide adult BMI-based judgments or body-shaming feedback.
- Camera use must be optional, permission-based, clearly explained, and stopped when the user leaves the relevant experience. Prefer on-device processing when feasible.
- Do not upload camera frames, pose landmarks, health details, or personal data unless a feature genuinely requires it and the user has been clearly informed.
- Recipe filters must distinguish allergies, intolerances, preferences, and clinician-directed dietary restrictions. Never guarantee allergy safety from an ingredient list alone; warn about hidden ingredients and cross-contact.
- Store secrets only in environment variables. Commit an `.env.example`, never real credentials.
- Apply least-privilege access, input validation, secure authentication, and data minimization.

## Engineering principles

- Inspect before changing. Preserve working code and existing conventions.
- Work in small, reviewable phases. Do not implement the whole product in one giant change.
- Before each phase, state scope, assumptions, files likely to change, and acceptance criteria.
- Keep web, mobile, API, and shared packages clearly separated if a monorepo is chosen.
- Use TypeScript, reusable components, clear domain boundaries, and accessible UI.
- Add tests for important calculations, recommendation filters, API behavior, and regressions.
- Run available lint, type-check, test, and build commands after meaningful changes. Report exact results.
- Do not invent completed features, test results, APIs, or integrations.
- Never overwrite user work or make destructive changes without explaining the impact and obtaining confirmation.
- Keep documentation current as architecture and decisions evolve.

## Suggested delivery phases

0. Repository audit, architecture decision record, development environment, and initial scaffold.
1. Design system, navigation, responsive app shell, and reusable components.
2. Authentication, onboarding, profile, and privacy foundations.
3. Home dashboard and activity data model.
4. AI assistant foundation with safe scope, clear disclaimers, and provider abstraction.
5. Exercise library and pose/movement processing prototype.
6. Yoga & Mobility, Meditation, and Breathing experiences.
7. Nutrition preferences, recipe search, and safe constraint filtering.
8. Planner, reminders, activity history, and progress.
9. Cross-platform QA, accessibility, security review, and deployment.

Do not skip the audit or silently change this phase order. Adjust only when repository evidence makes a change necessary, and explain why.

## Getting started

See [GEMINI.md](./GEMINI.md) for instructions to the coding agent. The initial task is to audit the empty/new repository, propose a maintainable monorepo structure for React web + Expo mobile + Express API, and present the plan before implementing the scaffold.
