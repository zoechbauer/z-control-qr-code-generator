---
applyTo: "docs/**/*.md"
---
# Project documentation writing guidelines

## General Guidelines

- Write clear, concise, present-tense documentation for developers and app users.
- Use the repository's actual names, versions, paths, scripts, and platform behavior.
- Verify commands against `package.json`, `angular.json`, `capacitor.config.ts`, or the named external repository.
- Keep architecture statements aligned with Angular 20 standalone components, lazy routes, Ionic 8, and
  Capacitor 8.
- State whether setup or behavior applies to web, Android, development, staging, or production.
- Document browser and native differences separately when they affect storage, connectivity,
  status bars, navigation, filesystems, email sharing, or printing.
- Keep privacy statements accurate and distinguish local persistence from QR content explicitly shared by email.
- Do not include credentials, signing passwords, keystore paths, private URLs, or other secrets.
- Do not instruct developers to edit generated environment files, `www/`, or generated Android web assets.

## Grammar

- Use present tense and active voice.
- Write factual statements and direct commands.
- Avoid vague modal phrases such as "could", "would", "might", or "possibly".
- Use second person for setup instructions.
- Keep list items parallel and lead with the action.

## Markdown Guidelines

- Use headings to organize content.
- Use tables only when columns make comparisons easier.
- Use bullet lists for independent requirements or steps.
- Use numbered lists only for ordered procedures.
- Use fenced code blocks for commands and keep commands on copyable, shell-independent lines.
- Use relative Markdown links for repository files.
- Update `docs/README.md` when adding or moving a guide.
- Update the root `README.md` for project-wide setup, architecture, package scripts, or source structure changes.
- Keep README structure examples and documented commands synchronized with the repository.

## Project-specific documentation

- Verify npm commands against `package.json`. Common development commands include `npm start`,
  `npm run start:prod`, `npm run lint`, `npm run build`, `npm test`, `npm run test:watch`,
  `npm test -- --watch=false`, and `npm run test:coverage`.
- Document environment configuration from `src/environments/environment.ts` and
  `src/environments/environment.prod.ts`; do not publish credential values or secrets.
- Preserve browser and native behavior separately when changes affect storage, connectivity,
  navigation, status bars, safe areas, filesystems, email, or printing.
- For Android work, document `npm run build`, `npx cap sync android`,
  `npx cap open android`, and the existing release guides under `docs/upload-to-google-playstore/`.
- For localized UI changes, list both `src/assets/i18n/en.json` and `src/assets/i18n/de.json`.
- Verify QR-specific limits and print settings against `src/environments/environment.ts`,
  `src/app/shared/enums.ts`, and `LocalStorageService`.
- Remove obsolete setup instructions instead of leaving alternative instructions that describe different architecture.

## AI/Maintainer Guidance

- Put repository-wide conventions in `.github/copilot-instructions.md`.
- Use `.github/instructions/*.instructions.md` for path-specific guidance.
- Keep instructions concise and operational: state the required action and its rationale.
- Avoid duplicating complete setup guides; link to `docs/` for detailed procedures.
- Keep frontend implementation and tests in this repository.
