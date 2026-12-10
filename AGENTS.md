# AGENTS.md

## What it is
Folio: Android editor for the career API (career-api-worker), built with Kotlin Multiplatform, Compose and Ktor. Android is the only target. It writes to the live API.

## Layout
- `composeApp/src/commonMain/kotlin/dev/sebas1705/careereditor/`: `data/` (api, model, repository), `presentation/` (screens, components, viewmodel), `security/`, `ui/theme/`, `utils/`
- `composeApp/src/androidMain/` (activity, secure storage, resources), `composeApp/src/commonTest/` (tests)
- Versions: `gradle/libs.versions.toml`. Workflows: `.github/workflows/tests.yml`, `release-apk.yml`
- Default branch: `development`; the local checkout may be behind it, check first.

## Commands (from the README and CI; not run when writing this file)
JDK 17 or newer (CI uses 17) and an Android SDK.
- Tests: `./gradlew :composeApp:testDebugUnitTest`
- Debug install, no token: `./gradlew :composeApp:installDebug`
- With the embedded token (only if the owner asks): `doppler run -- ./gradlew :composeApp:installDebug`
- Release build as CI does it: `./gradlew :composeApp:assembleRelease` (unsigned without the signing variables)
- No lint task is configured in CI.

## Conventions
- English in code, comments, docs, commits and PRs. Short imperative commit subjects.
- Keep logic in `commonMain` and cover it in `commonTest`.
- Only debug builds allow plain HTTP; keep release HTTPS-only.

## Trying writes safely
Saves go to production by default. Run career-api-worker locally with a throwaway secret (`npx wrangler dev --local --port 8787 --var API_SECRET:<value>`) and set the app URL in Settings to `http://10.0.2.2:8787`.

## Do not
- Do not attach any APK to a GitHub release or share it publicly: a build made with `API_TOKEN` contains the write token and anyone can extract it. Distribution is Firebase App Distribution only.
- Do not create or push `v*` tags or run the `Release APK` workflow: both publish a release.
- Do not weaken the release workflow's secret scoping, disabled build cache or pinned versions.
- Never commit or print tokens, keystores (`*.jks`), passwords or service-account JSON. They live in Doppler project `folio`; `doppler.yaml` binds `folio/dev`.
- Public repository: no private information or local machine paths.

## Owner only
Releases, Doppler secrets and rotation, signing keystore, Firebase and GitHub settings. Commit or push only when asked, with the configured git identity and no `Co-Authored-By` or other trailers.
