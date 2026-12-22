# z-control QR Code Generator Instructions

## Project summary

This is an Ionic 8 and Angular 20 standalone application that creates, previews, saves, prints, and shares QR codes.
The app supports browser and Android builds. It uses local storage, the Capacitor Filesystem and email plugins, and
English/German translations.

There is no Firebase backend or authentication layer in this repository. Do not add Firebase assumptions or backend
implementations unless the task explicitly changes the project architecture.

## Technology and versions

- Angular 20 standalone components with `bootstrapApplication`
- Ionic 8 standalone components
- TypeScript 5.9 in strict mode
- RxJS 7 for shared state and subscriptions
- `@ionic/storage-angular` and `@ionic/storage` for persisted settings
- `@ngx-translate/core` for English/German localization
- `angularx-qrcode` for QR rendering
- `jspdf` for PDF generation
- Capacitor 8 and `@capacitor/filesystem`
- `capacitor-email-composer` for native email sharing
- Karma/Jasmine for frontend unit tests
- Angular CLI and SCSS

## Important source locations

- `src/main.ts`: application bootstrap and global Ionicons registration
- `src/app/app.component.ts`: native platform setup, system bars, and storage initialization
- `src/app/app.config.ts`: Ionic, router, HTTP, translation, storage module, and email composer providers
- `src/app/app-routes.ts`: root route configuration
- `src/app/tabs/tabs-routes.ts`: `qr` and `settings` tab routes
- `src/app/tab-qr/`: QR creation workflow page
- `src/app/tab-settings/`: settings and accordion page
- `src/app/services/`: QR, email, print, file, storage, validation, alert, toast, and platform services
- `src/app/ui/components/`: reusable headers, accordions, dialogs, feedback, and spinner components
- `src/app/shared/enums.ts`: shared enums
- `src/assets/i18n/en.json` and `src/assets/i18n/de.json`: translations
- `src/environments/environment.ts` and `environment.prod.ts`: environment and app configuration
- `capacitor.config.ts`: Capacitor app identity and web output
- `android/`: generated native Android project
- `docs/`: development, testing, Android build, and Google Play guides

## Architecture rules

- Use Angular standalone components. Do not introduce a root `AppModule`.
- Prefer `inject()` and `ApplicationConfig` providers over constructor-based DI or new NgModules.
- Keep route-level pages lazy-loaded through `app-routes.ts` and `tabs-routes.ts`.
- Keep presentation and lifecycle coordination in pages/components.
- Put persistence, filesystem, email, print, QR, validation, platform, and formatting behavior in services.
- Use `BehaviorSubject`/RxJS observables for shared state and unsubscribe subscriptions on component destruction.
- Preserve browser and Android behavior separately. Use `Capacitor.isNativePlatform()` or existing platform abstractions
  when native APIs differ from web APIs.
- Do not store QR content in server-side or external services. Preserve local-only and privacy-first behavior.

## Code conventions

- Follow strict TypeScript and Angular strict-template settings.
- Use PascalCase for classes, components, interfaces, and type aliases.
- Use camelCase for variables, methods, properties, and functions.
- Use ALL_CAPS for constants.
- Use semantic HTML and existing Ionic components.
- Prefer `const`, arrow functions, template literals, and ES2022 syntax.
- Use meaningful names and small functions with one responsibility.
- Add contextual `console.error` or `console.warn` messages for storage, filesystem, email, print, and input failures.
- Avoid `as any`; prefer existing types and typed injection tokens.
- Keep comments limited to non-obvious intent or external-service behavior.
- Follow the existing 120-character lint limit.

## Environment and generated files

- `src/environments/environment.ts` and `environment.prod.ts` contain app configuration.
- Keep environment keys synchronized with `src/environments/environment.prod.ts`.
- Do not hand-edit `www/` or generated Android web assets.
- Do not commit signing properties, keystores, credentials, private URLs, or other secrets.
- Preserve `appId: at.zcontrol.zoe.qrcodeapp` and the existing app name unless the task explicitly changes product identity.

## Local storage

- Use `LocalStorageService` instead of direct storage access in application code.
- Call `Storage.create()` before the first get/set operation.
- Preserve defaults for language, saved email addresses, and print settings.
- Supported languages are `en` and `de`; update both translation files for user-visible changes.
- Add unit tests whenever storage initialization or persisted-state behavior changes.

## Browser and Android behavior

- File export differs: Android writes through `@capacitor/filesystem`; web creates downloadable blobs.
- Native email sharing uses `capacitor-email-composer`; web uses `mailto:`/window navigation behavior.
- Test native and web paths for QR generation, PNG/PDF export, email sharing, printing, permissions, and file cleanup.
- Preserve Android permissions and the Documents-directory file cleanup behavior.
- Clean temporary QR output only through existing `FileUtilsService` behavior.

## Testing

Frontend tests use Karma and Jasmine.

```bash
npm test
npm test -- --watch=false
npm run test:watch
npm run test:coverage
npm test -- --watch=false --include='src/app/path/to/changed.spec.ts'
npm run lint
npm run build
```

Use `npm test -- --watch=false --include='src/app/path/to/changed.spec.ts'` as a template and replace the path with the spec that covers the changed code. Run the relevant focused spec, or the full suite when the change affects shared behavior. Run `npm run build` for frontend production configuration changes. Follow Arrange-Act-Assert and test independent, repeatable behavior. Do not modify tests only to make an implementation pass.

## Build workflow

```bash
npm install
npm start
npm run lint
npm run build
npx cap sync android
npx cap open android
```

Before Android release work:
- run `npm run build`
- run `npx cap sync android`
- open the Android project in Android Studio and use the documented signed-release workflow

## Commit messages

Use the Conventional Commit structure for commit messages:

```text
<type>[optional scope]: <imperative summary>

- <changed behavior or implemented improvement>
- <second change>
- <third change>
- <validation result>
```

Rules:
- Use one lowercase type such as `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `build`, or `ci`.
- Add an optional scope when it identifies the affected area, for example `fix(storage): ...` or `feat(qr): ...`.
- Keep the summary concise, imperative, and without a trailing period.
- Separate the summary and commit body with a blank line.
- Use a hyphen and a leading capital for each bullet.
- Describe observable outcomes, not implementation trivia alone.
- Preserve existing user-authored changes and do not create a commit unless the user asks.

## Generated and sensitive files

- Do not hand-edit `www/` or generated Android web assets.
- Do not commit `.env`, `.env.local`, generated environment files, keystores, or Android signing properties.
- Use npm to change dependencies and commit `package-lock.json` together with the dependency manifest.
- Preserve existing Android Gradle and Capacitor configuration unless the task explicitly requires a platform upgrade.

## Documentation

- Put project guides in `docs/`.
- Update `docs/README.md` when adding or moving a guide.
- Update the root `README.md` for project-wide setup or architecture changes.
- Keep Markdown factual, concise, and in present tense.
- Use active voice, direct commands, working relative links, and current package names.
- Verify every documented command against `package.json` or a named external repository.
- Do not document private URLs, credentials, signing values, or other secrets.

## Change checklist

Before completing a code change:
- identify the smallest relevant test and run it
- run `npm run build` for frontend production configuration changes
- run `npm run lint` for TypeScript or template changes
- run `npx cap sync android` for web asset or Capacitor plugin changes
- check native and web behavior when storage, routing, email, filesystem, permissions, or platform code changes
- verify no secrets or generated environment files are included
- update directly related documentation
