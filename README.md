# Hospital Billing & Payment App

A static SMART on FHIR web application for GitHub Pages that signs in against the SMART Health IT R4 sandbox (or a compatible SMART launch endpoint), displays patient identity, and retrieves read-only hospital billing, claim, explanation of benefit (EOB), and coverage records.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts SMART on FHIR authorization using `FHIR.oauth2.authorize()` with read-only patient and billing scopes, then redirects to `index.html`. |
| `index.html` | Main view after sign-in (`FHIR.oauth2.ready()`). Displays patient identity first, followed by billing and payment details, loading states, sandbox fallbacks, error text, and sign-out. |
| `health.html` | Static hosting smoke check page. |
| `.nojekyll` | Ensures GitHub Pages serves static files directly as-is without Jekyll processing. |
| `README.md` | Publishing instructions, scope details, and verification steps. |

## GitHub Pages Setup and Verification

1. Place `launch.html`, `index.html`, `health.html`, `.nojekyll`, and `README.md` at the root of a GitHub repository (no build step or backend required) and push them to `main`.
2. In your repository, go to **Settings → Pages → Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, and save.
3. Wait for the site to build, then open `launch.html` to start sign-in on the SMART sandbox.
4. Approve access in the sandbox; the browser returns to `index.html` and renders the patient's identity along with any available billing/EOB records (or a clear message if no matching billing records exist or a field is not recorded in the sandbox).

### Default GitHub Pages URLs

| Page | Default GitHub Pages URL |
| --- | --- |
| App home (after sign-in) | `https://<owner>.github.io/<repo>/` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |

These URLs assume a project repository using the default domain. A user or organization site named `<owner>.github.io` is served from `https://<owner>.github.io/`.

## SMART Sign-In and Billing Scopes

`launch.html` uses `fhirclient@3.0.1` (`https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`) to initiate authorization against the SMART Health IT R4 sandbox and redirect to `index.html`.

The configured `scope` string is:

```text
launch/patient openid fhirUser patient/Patient.read patient/ExplanationOfBenefit.read patient/Claim.read patient/Coverage.read patient/Account.read
