# California El Niño Planning Teams test

This repository tests the `teams-integrated-authorization` workflow and the
ArcGIS component migration on California El Niño Planning before any change to
production (`jonpedder/california-el-nino-planning`, which is unchanged). It is
a copy of production commit `f8abd70`, published at
`https://jonpedder.github.io/california-el-nino-planning-teams-test/`.

## What differs from production

| Area | Test copy |
| --- | --- |
| ArcGIS OAuth client | Test client `G0v7gtANMj18q3sy` (`config.js`, `analysis.js`, `src/teams-oauth.js`) |
| Teams app | New app ID `7d3f9a52-4c1e-4b8a-9e2d-5f61c0a8b914`, named **El Niño Planning Test**, with a personal app and a channel tab |
| Browser storage | Own preference key and SDK namespace (`california-el-nino-planning-teams-test`), so it does not share sign-in or settings with production on `jonpedder.github.io` |
| Deprecated APIs | `geometryEngine` replaced by geometry operators; the `arcgis-measurement` widget wrapper replaced by the 2D distance and area and 3D direct-line and area measurement components |
| Sign-in in Teams | The Teams host signs in once and renews the session (below). Each page shows **Checking your ArcGIS session…** until the credential arrives |
| Data | Uses the same live layers as production. The test copy is **not** read-only |

Standalone (outside Teams) the pages behave as production: signing in is
optional and the gate in `src/teams-gate.js` stays inactive.

## Sign-in and session renewal

The Teams tab opens `teams-host.html`. It shows **Restoring your ArcGIS
session…**, signs in once with the ArcGIS authorization-code flow (PKCE) and
passes the credential in memory to the Planning Map, Analysis and Settings
pages, which load in its iframe.

- The refresh token is limited to 12 hours, so users sign in about once a day.
- The host renews the access token before it expires and when the tab becomes
  visible, Teams resumes the app or a page asks for the credential.
- Signing out removes the saved state and revokes the refresh token.

Storage risk: pages on `jonpedder.github.io` share one browser origin, so any
page there could read the saved refresh token. The 12-hour limit and
revocation on sign-out reduce, but do not remove, that risk.

## Before installing (owner)

Add these redirect URIs to the **test** OAuth registration
(`G0v7gtANMj18q3sy`). Keep its existing redirects:

- `https://jonpedder.github.io/california-el-nino-planning-teams-test/teams-oauth-callback.html`
- `https://jonpedder.github.io/california-el-nino-planning-teams-test/` (standalone use)
- `https://jonpedder.github.io/california-el-nino-planning-teams-test/index.html`
- `https://jonpedder.github.io/california-el-nino-planning-teams-test/analysis.html`
- `https://jonpedder.github.io/california-el-nino-planning-teams-test/settings.html`

## Install in Teams

1. Zip `teams-app/manifest.json`, `teams-app/color.png` and
   `teams-app/outline.png` with the files at the ZIP root
   (`California-El-Nino-Planning-Teams-Test-v1.0.0.zip`).
2. In Teams, select **Apps** > **Manage your apps** > **Upload an app** >
   **Upload a custom app**, choose the ZIP and select **Add**.
3. In a channel select **+**, choose **El Niño Planning Test** and **Save**.
4. Select **Sign in with ArcGIS** and confirm the Planning Map opens.

## Test plan

1. **Navigation**: move between Planning Map, Analysis and Settings without
   another sign-in.
2. **Tab switching**: switch to other Teams tabs and back; the app restores
   without asking for sign-in.
3. **Measurement**: Distance, Area and Clear work in the 2D map and 3D scene.
4. **Analysis**: area and population estimates match production.
5. **Console**: no ArcGIS deprecation warnings.
6. **Sign-out**: Settings or the header sign-out returns the tab to the sign-in
   card.

## Test results

| Date | Client | Result |
| --- | --- | --- |
