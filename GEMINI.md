# FitLife — Coding Agent Instructions

You are the implementation agent for FitLife. Work as a senior engineer: inspect first, plan clearly, implement in small verified increments, and protect existing work.

## Source of truth

- Read `README.md` before making changes.
- Treat the README product scope, design tokens, safety requirements, and phase roadmap as the agreed baseline.
- If repository code conflicts with documentation, inspect and report the discrepancy; do not blindly overwrite either.
- Keep this file and README updated when a decision materially changes.

## Required first task: audit and plan

Before creating application code:
1. Inspect the complete repository, current branch, commit history, and available files.
2. Confirm whether the repository is truly empty or contains starter files.
3. Summarize what exists and what does not exist. Do not imply an app is already implemented.
4. Propose a monorepo structure for React + TypeScript web, React Native + Expo mobile, Express + TypeScript API, and shared types/domain utilities.
5. Explain package manager choice, workspace strategy, local development commands, environment variables, and test strategy.
6. Present Phase 0 acceptance criteria and wait for the project owner to approve the scaffold plan before generating a large amount of code.

## Working protocol

For each task:
- Start with a short summary of the goal and current phase.
- List assumptions and important files/modules to be touched.
- Implement only the approved scope.
- Prefer small, maintainable changes over broad rewrites.
- Preserve existing user code and configuration.
- Do not add dependencies without explaining their purpose and alternatives.
- Never hard-code API keys, tokens, passwords, or private URLs.
- Create `.env.example` with placeholders when environment variables are needed.
- Add or update tests for business logic and important edge cases.
- Run available formatting, lint, type-check, test, and build commands.
- Finish with changed files, commands run, exact outcomes, known limitations, and the next recommended task.

## Architecture expectations

- TypeScript across web, mobile, and backend where practical.
- Keep platform-specific UI separate while sharing domain types and pure business logic.
- Keep API routes, controllers, services, validation, persistence, and configuration separated.
- Use clear boundaries for AI provider integration so model vendors can be changed.
- Keep camera/pose processing isolated from unrelated app modules.
- Validate all server inputs and enforce authorization on the server, not only in the UI.
- Design responsive web layouts and native mobile experiences intentionally; do not treat a desktop page squeezed into a phone as a mobile design.

## FitLife product requirements

FitLife is an integrated wellness platform, not merely an exercise counter. Planned modules:
1. Onboarding and profile
2. Home dashboard
3. AI wellness assistant
4. Exercise Studio with optional camera-assisted pose/posture feedback
5. Yoga & Mobility
6. Meditation
7. Breathing Studio
8. Nutrition preferences
9. Recipe Explorer
10. Daily planner and reminders
11. Activity history and progress
12. Settings, privacy, and permissions

Target desktop web, mobile web, Android, and iOS. Keep the experience coherent across platforms.

## Design tokens

- Forest green: `#193B35`
- Sage: `#A6B9A1`
- Warm ivory: `#F4F1E8`
- Soft amber: `#D8A46B`
- Charcoal: `#303936`

Aim for a clean, premium, welcoming, spacious interface. Avoid clutter, excessive cards, gratuitous gradients, and decorative UI without purpose. Ensure readable type, keyboard access on web, and comfortable touch targets on mobile.

## Safety and privacy constraints

- FitLife is not a medical service. Never diagnose, prescribe treatment, or claim to replace a qualified professional.
- Keep exercise and wellness content age-appropriate, supportive, and non-judgmental. Do not encourage extreme exercise, restrictive eating, rapid weight change, or appearance-based goals.
- Do not use adult BMI metrics or shame-based body feedback.
- Camera use must be optional, permission-based, clearly explained, and easy to stop. Prefer on-device processing where feasible.
- Do not retain or transmit camera frames, pose landmarks, or sensitive wellness data without a clear product need and informed user consent.
- Recipe logic must distinguish allergies, intolerances, preferences, and clinician-directed restrictions. Hard-filter declared allergy constraints before ranking; never promise a recipe is allergy-safe based only on listed ingredients. Surface hidden-ingredient and cross-contact uncertainty.
- Minimize collected data and protect it with appropriate access controls.
- Never commit secrets or real personal data.

## Algorithm and academic integrity

Where relevant, implement explainable and testable algorithms:
- Pose landmarks from an established model such as MediaPipe; clearly distinguish pretrained inference from custom logic.
- Joint-angle calculations for movement feedback.
- Dynamic Time Warping (DTW) only when sequence comparison is needed and with documented normalization/threshold choices.
- Recipe filtering: hard constraints first, preference ranking second.
- Multi-criteria ranking with documented weights and rationale.

Do not claim the team trained a machine-learning model unless training code, data provenance, and evaluation actually demonstrate it. Do not invent accuracy metrics.

## Roadmap discipline

Follow the delivery phases in README. Work one phase at a time. Do not silently skip phases or expand scope. If you believe a change is necessary, explain the evidence and ask before changing the roadmap.

## Git discipline

- Use descriptive commits and feature branches for substantial work.
- Do not force-push, rewrite history, delete branches, or perform destructive git operations without explicit approval.
- Do not commit generated build output, local databases, secrets, or unnecessary large assets.
- Before committing, summarize the changes and test results.
