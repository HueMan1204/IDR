# Patient Care Smart App

A provider-facing SMART on FHIR clinical dashboard that helps outpatient clinicians search patients by name or age, isolate separated clinical records by Date of Service (DOS), visualize longitudinal disease progression, manage a weekly or monthly provider appointment calendar with `.ics` reminders, and share an encrypted International Patient Summary (IPS) via a SMART Health Link QR code. It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds **synthetic patients only**.

- **App:** https://hueman1204.github.io/PatientCareApp/launch.html
- **Repository:** https://github.com/HueMan1204/PatientCareApp

## Launch instructions

| Item | Value |
| --- | --- |
| Exact starting URL | `https://hueman1204.github.io/PatientCareApp/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No manual launcher setup is needed: `launch.html` already encodes the sandbox configuration. |
| Launch mode & test account | Provider standalone launch (`launch_type: "provider-standalone"`). Any demo practitioner in the sandbox dropdown works, and **any password** (or leaving the password as pre-filled) is accepted. |
| Settings to enter | None. All configuration is public and built into `launch.html` (see Requirement 3). |

Steps to launch and verify the app works:

1. Open `https://hueman1204.github.io/PatientCareApp/launch.html`. The page shows **"Starting provider sign-in…"** and redirects to the SMART sandbox.
2. On **Practitioner Login**, choose any demo practitioner from the dropdown and click **Login** (any password works).
3. If **Authorize App Launch** appears, review the requested permissions and click **Approve**.
4. The browser redirects to `index.html`. **How you know you're in:** the top header displays **Patient Care Smart App**, the signed-in Practitioner's name pill, a **Sign out** button, two top tabs (**Patient Care & Charts** and **Provider Appointment Calendar**), and **1. Find & Select Patient** pre-loaded with up to 50 patients.
5. **Try a first action to confirm it works:**
   - In **1. Find & Select Patient**, type `a` in **Patient Name** (or `30-60` in **Age or Range**) and click **Search**. A filtered list of matching synthetic patients appears.
   - Click **View Chart** on any patient. The **Active Patient Chart** banner, **2. Clinical & Disease Progression Chart**, and **3. Filter All Clinical Records by Date of Service (DOS)** load below.
   - Click **Select All DOS** (or check individual DOS chips) to see separated **Encounters**, **Problems**, **Allergies**, **Medications**, **Immunizations**, **Vital Signs**, and **Lab & Diagnostic Results** update live.
6. **Optional extra checks:**
   - In **4. Schedule Follow-up & Reminders**, pick a future date/time, type `Follow-up BP check`, and click **Book Appointment**, then click the **Provider Appointment Calendar** tab at the top to view the appointment in **Week View** or **Month View**.
   - In **5. Share International Patient Summary (SMART Health Link)**, click **Create SMART Health Link & QR Code** and scan the QR code with a phone camera or open the generated viewer link.

If sign-in shows an error (for example, from refreshing an expired single-use OAuth code), click **Retry Sign-In** on `launch.html` or open `launch.html` in a fresh tab and repeat from step 1.

## Requirement 1: Working app and clear purpose

**Who the app is for:** outpatient physicians, nurse practitioners, and clinical care coordinators.

**What problem it solves:** reviewing a patient's history before or during a visit often forces clinicians to click through scattered EHR tabs where vital signs and lab results are mixed in a single stream, records from different Dates of Service (DOS) are hard to isolate to one encounter, longitudinal disease trends are buried in text rows, and follow-up scheduling or care-summary sharing requires switching tools.

**What was built and changed from the starter app:**
The starter app was a single-patient standalone page (`My summary`) that signed in as one patient, displayed five plain bulleted lists, and created a SMART Health Link. This project transforms it into a **provider-facing clinical workspace**:

- Switched from patient launch to **Provider Standalone launch** (`Practitioner` sign-in with `user/*.*` scopes) and displays the active practitioner's identity in the header.
- Added **multi-patient search** by **Patient Name** and **Age or Age Range** (e.g., `45` or `30-60`).
- Separated `Observation` records into two distinct clinical panels—**Vital Signs** vs. **Lab & Diagnostic Results**—and added `Encounter` visit history.
- Built a **unified DOS checkbox filter** (**Select All DOS**, **Latest DOS Only**, **Clear All**, plus per-date chips) that filters all seven clinical sections simultaneously.
- Added an interactive **Chart.js Clinical & Disease Progression Chart** plotting quantitative vitals and lab trends (including multi-component Systolic/Diastolic Blood Pressure) across DOS dates.
- Added **follow-up appointment booking** (`Appointment`) with `.ics` calendar reminder downloads and a dedicated **Provider Appointment Calendar** top tab with **Week View** and **Month View** grids.
- Upgraded the IPS generator to include both **Vital Signs** (`8716-3`) and **Results** (`30954-2`) sections, wrapped in a custom 3D brand UI matching the Patient Care Smart App logo.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic Synthea data).

| Resource | Example Request(s) | What the app does with the response |
| --- | --- | --- |
| Practitioner | `GET Practitioner/{id}` (via `client.user.fhirUser`) | Reads the signed-in provider's name and resource type for the top header badge, links booked appointments to the practitioner, and scopes the Provider Appointment Calendar. |
| Patient | `GET Patient?_count=50&name=a&birthdate=le1996-12-21&birthdate=ge1965-12-21`<br>`GET Patient/{id}` | Populates the searchable patient directory (applying server-side `birthdate` bounds and exact client-side age filtering), renders the **Active Patient Chart** demographics banner, and supplies the IPS `Patient` entry. |
| Encounter | `GET Encounter?patient={id}&_count=100` | Renders visit types, statuses, and dates in the **Encounters / Visits** card and contributes visit dates to the unified DOS checkboxes. |
| Condition | `GET Condition?patient={id}&_count=100` | Populates the **Problems / Conditions** card (showing condition name, clinical status such as `[active]`, and DOS badge) and builds the IPS Problems section (`11450-4`). |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=50` | Populates the **Allergies & Intolerances** card filtered by DOS and builds the IPS Allergies section (`48765-2`). |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=100` | Populates the **Medications** card (medication display name, order status, and DOS badge) and builds the IPS Medications section (`10160-0`). |
| Immunization | `GET Immunization?patient={id}&_count=50` | Populates the **Immunizations** card (vaccine name and administration DOS) and builds the IPS Immunizations section (`11369-6`). |
| Observation | `GET Observation?patient={id}&_count=250` | `isVitalObservation()` splits responses by `Observation.category` and LOINC codes into the **Vital Signs** card vs. **Lab & Diagnostic Results** card; numeric values feed the **Chart.js** progression chart and IPS Vital Signs (`8716-3`) / Results (`30954-2`) sections. |
| Appointment | `GET Appointment?actor={patientId}&_count=50`<br>`GET Appointment?actor=Practitioner/{id}&_count=100`<br>`POST Appointment` | Displays the patient's past/upcoming visits, triggers the **Upcoming Appointment Reminder** banner with `.ics` export, and populates the **Provider Appointment Calendar** Week/Month grid (falling back to browser `localStorage` if the public sandbox blocks `POST` writes). |

**How resources connect in code (`index.html`):** every clinical resource references `Patient/{id}` via `patient`, `subject`, or `Appointment.participant[].actor`. `selectPatient()` fetches all chart resources in parallel with `Promise.all()`, while `getResourceDate()` extracts the clinical timestamp (`effectiveDateTime`, `period.start`, `occurrenceDateTime`, `authoredOn`, `onsetDateTime`, or `recordedDate`) so every item can be sorted newest-first and filtered by `YYYY-MM-DD` DOS checkboxes.

## Requirement 3: SMART workflow and settings

**SMART Library:** [`fhirclient.js` v3.0.1](https://docs.smarthealthit.org/client-js/) loaded via jsDelivr CDN (`FHIR.oauth2.authorize` and `FHIR.oauth2.ready`).

| Setting / Step | Actual Configuration & Behavior in This App |
| --- | --- |
| Launch type | **Provider Standalone launch** (`launch_type: "provider-standalone"`, `launch_prov: "1"`, `skip_login: false` Base64URL-encoded into `simConfig` in `launch.html`). It also supports EHR launch if `?iss=` and `?launch=` query parameters are provided. No `launch/patient` scope is requested at sign-in so the clinician isn't locked to a single patient and can search across patients. |
| FHIR server URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{encodedSim}/fhir` (built dynamically in `launch.html`, or overridden by `?iss=`). |
| Client ID | `my_web_app` — a public client identifier accepted by the SMART sandbox. Because this is a static browser-based public client, there is **no client secret**; PKCE secures the code exchange instead. |
| Scopes requested & what they allow | `openid fhirUser profile offline_access user/*.*` (plus `launch` only if an EHR launch token is present):<br>• `openid` & `fhirUser`: return an OIDC ID token containing the signed-in `Practitioner/{id}` URL.<br>• `profile`: provides basic user profile claims.<br>• `offline_access`: requests refresh capability where supported by the sandbox.<br>• `user/*.*`: grants provider-level read/write access to resources the signed-in practitioner is authorized to see—required to search across `Patient` records, read all 7 clinical resource types, and `POST` new `Appointment` resources. |
| Redirect URI | `index.html` — resolved relative to `launch.html` to `https://hueman1204.github.io/PatientCareApp/index.html`. |
| How sign-in & PKCE token exchange work | 1. **Discovery & Redirect (`launch.html`):** `sessionStorage.clear()` removes stale sessions, then `FHIR.oauth2.authorize(authConfig)` fetches `{iss}/.well-known/smart-configuration` to discover the `authorization_endpoint` and `token_endpoint`. `fhirclient.js` generates a cryptographic `state` parameter and PKCE `code_verifier` / `code_challenge`, saves them in `sessionStorage`, and redirects the browser to the SMART sandbox.<br>2. **Login & Approval (Sandbox):** The user signs in as a Practitioner and approves the requested scopes; the authorization server redirects back to `index.html?code=…&state=…`.<br>3. **Code-to-Token Exchange (`index.html`):** `FHIR.oauth2.ready()` verifies that the returned `state` matches `sessionStorage`, sends a `POST` request with the authorization `code` and PKCE `code_verifier` to the `token_endpoint`, and receives the `access_token` and `id_token`.<br>4. **Authenticated FHIR Calls:** `ready()` resolves to an authenticated `client` instance; every `fhirClient.request()` and `fhirClient.create()` automatically attaches `Authorization: Bearer <access_token>`. |

## Requirement 4: Accurate and understandable information

- **When data is missing or empty:**
  - Missing demographic fields display explicit labels: `"Name not recorded"`, `"gender not recorded"`, `"DOB: not recorded"`, and `"age not recorded"`.
  - Resources without a clinical timestamp display a `"No DOS"` badge and group under `"No DOS Recorded"` in the DOS filter bar so undated records are never hidden.
  - When a clinical section has zero items for the checked DOS dates, the card explicitly states **"No records returned for selected DOS (record may be incomplete)"** (or **"Check a DOS chip above to view records"** when all DOS chips are cleared), making clear that an empty server response or date filter does not guarantee the patient has no allergies, conditions, or medications.
  - If a patient has no numeric observations, the chart hides the canvas and shows: *"No numeric observations available to plot for this patient."*
- **When a request fails:**
  - Authorization or patient-load failures display a visible red error banner (`#error`) in plain language, and `launch.html` hides the spinner and reveals **Retry Sign-In** and **Back to Dashboard** buttons.
  - Patient directory search failures report `"Search failed: <reason>"` directly below the search bar.
  - Individual clinical section queries (`searchByPatient()`) catch per-resource errors gracefully so one unavailable resource endpoint does not crash the rest of the patient's chart.
  - When the public SMART sandbox rejects `POST /Appointment` writes (read-only restriction), the app notifies the user: *"Appointment saved locally with reminder and synced to Provider Calendar."*
- **When the app shows only part of the record (truncation & formatting limits):**
  - To keep browser performance responsive, directory searches request up to **50 patients** (`_count=50`) and show `"Showing N patient(s)."`
  - Per-patient clinical reads request up to **100** `Encounter`, `Condition`, and `MedicationRequest` records, **50** `AllergyIntolerance`, `Immunization`, and `Appointment` records, and **250** `Observation` records (`_count=250`).
  - Generated IPS SMART Health Link bundles include at most the **15 most recent Vital Signs** and **25 most recent Lab Results** so encrypted QR payloads remain compact and fast to scan.
  - Long synthetic floating-point values (e.g., `68.24598685733501 mg/dL`) are rounded to two decimal places (`68.25 mg/dL`) via `roundNumber()`.

## Requirement 5: Responsible development

- **Source of test data (Synthetic Only):** All patient and practitioner data comes exclusively from the public SMART Health IT R4 sandbox (`launch.smarthealthit.org`), which contains synthetic Synthea records. No real patients or PHI are accessed, and the app must not be used with real clinical data without production security controls.
- **What the app can access:** Using provider standalone launch (`user/*.*`), the app accesses synthetic `Practitioner`, `Patient`, `Encounter`, `Condition`, `AllergyIntolerance`, `MedicationRequest`, `Immunization`, `Observation`, and `Appointment` resources permitted by the sandbox token, plus browser `localStorage` solely for demo appointment fallback (`pca_appts_*`).
- **Keeping tokens, passwords, and secrets out of GitHub and the recorded demo:**
  - **GitHub repository:** Contains static HTML/CSS/JS only—zero passwords, client secrets, API keys, or hardcoded bearer tokens. As a public SMART client, PKCE replaces any client secret.
  - **Browser runtime & exports:** OAuth2 `access_token` and PKCE state live strictly in tab-scoped `sessionStorage` managed by `fhirclient.js` and are wiped immediately when clicking **Sign out** or starting a new launch. Exported `.ics` calendar files contain only appointment time and summary text—never tokens. For SMART Health Links, the 32-byte AES-256-GCM decryption key is generated in-browser (`crypto.getRandomValues`) and appended after `#` in the viewer URL (`#shlink:/…`), which browsers do not send in HTTP requests to the viewer server.
  - **Recorded demo:** The UI never prints raw OAuth `access_token` strings on screen, the sandbox login masks the demo password field, and browser DevTools (`sessionStorage` / Network `Authorization` headers) are kept closed during recording so bearer tokens never appear on video.

## Requirement 6: "Kill the Clipboard" feature (Optional)

**Requirement 6: Not applicable (provider-facing app), though IPS + SMART Health Link QR sharing is fully implemented.**
Because Patient Care Smart App is built for clinicians rather than patient self-registration, patient intake clipboard replacement is marked *Not applicable*. However, **Section 5** implements a working **International Patient Summary (IPS)** and **SMART Health Link (SHL)** workflow (`ipsBundle()` and `createHealthLink()`):

1. The app compiles the selected patient's demographics, Problems (`11450-4`), Allergies (`48765-2`), Medications (`10160-0`), Immunizations (`11369-6`), Vital Signs (`8716-3`), and Lab Results (`30954-2`) into a standard FHIR R4 `document` Bundle (`Composition` LOINC `60591-5`).
2. It encrypts the IPS JSON in the browser using `jose` (`CompactEncrypt`, `alg: "dir"`, `enc: "A256GCM"`) with a random 256-bit key, uploads the ciphertext to the public SHL demo server (`https://api.vaxx.link/api/shl`), and encodes the manifest URL + decryption key into a `shlink:/` viewer link and **220×220 QR code**.
3. **How it reduces repeated data entry:** Patients or external specialists can scan the QR code on their phone to open a structured, portable clinical summary immediately—avoiding paper printouts and repeated manual re-typing of medications, allergies, problems, and recent labs during referrals or follow-up visits.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Provider standalone entry page: clears prior `sessionStorage`, encodes `simConfig`, and initiates SMART OAuth2 + PKCE authorization via `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and full provider dashboard: top workspace tabs, patient name/age search, Chart.js progression trends, unified DOS checkbox filtering across 7 separated clinical sections, follow-up `Appointment` booking with `.ics` reminders, Week/Month Provider Calendar, and IPS SMART Health Link QR code generator. |
| `README.md` | Launch instructions, requirement-by-requirement documentation, and architecture diagram. |
| `.nojekyll` | Ensures GitHub Pages serves static files directly without Jekyll processing. |

## Diagram

```mermaid
sequenceDiagram
  autonumber
  actor P as Practitioner (Provider)
  participant L as launch.html (GitHub Pages)
  participant A as SMART Sandbox (Auth)
  participant I as index.html (GitHub Pages)
  participant F as SMART Health IT R4 FHIR
  participant J as jose (CDN)
  participant V as api.vaxx.link

  P->>L: Open launch.html
  L->>A: authorize() with provider-standalone simConfig & user/*.* scopes (PKCE)
  A-->>P: Practitioner Login + Approve permissions
  A->>I: Redirect to index.html?code=…&state=…
  I->>A: FHIR.oauth2.ready() exchanges code + code_verifier for token
  A-->>I: access_token + id_token (fhirUser)

  Note over P,F: Workspace & Provider Calendar Initialization
  I->>F: GET Practitioner/{id} (from fhirUser)
  F-->>I: Practitioner profile
  par Initial Patient Directory & Provider Schedule
    I->>F: GET Patient?_count=50 (& optional name / birthdate bounds)
    F-->>I: Patient Bundle
  and Provider Schedule
    I->>F: GET Appointment?actor=Practitioner/{id}&_count=100
    F-->>I: Appointment Bundle (+ merge localStorage fallback bookings)
  end
  P->>I: Switch to Provider Appointment Calendar tab (Week / Month View)
  I-->>P: Render 7-day Week or Month calendar grid

  Note over P,F: Patient Chart, Progression Chart & Unified DOS Filter
  P->>I: Search by Name/Age & click View Chart
  I->>F: GET Patient/{id}, Encounter, Condition, AllergyIntolerance, MedicationRequest, Immunization, Observation, Appointment
  F-->>I: Clinical resources
  I->>I: Separate Vital Signs vs. Lab Results, plot Chart.js trends, build DOS checkboxes
  P->>I: Toggle DOS checkboxes (Latest / Select All / Specific DOS)
  I-->>P: Filter all 7 separated clinical sections to checked DOS dates

  Note over P,F: Follow-up Booking & .ics Reminder
  P->>I: Submit follow-up date, clinical note & reminder lead time
  I->>F: POST Appointment (fallback to localStorage if sandbox is read-only)
  I-->>P: Display reminder banner, .ics download & update Provider Calendar

  Note over P,V: SMART Health Link (IPS)
  P->>I: Click Create SMART Health Link & QR Code
  I->>I: Assemble IPS Document Bundle (6 clinical sections)
  I->>J: CompactEncrypt(Bundle), alg=dir, enc=A256GCM
  J-->>I: JWE ciphertext + random 32-byte key
  I->>V: POST /api/shl {}
  V-->>I: { id, managementToken }
  I->>V: POST /api/shl/{id}/file (Authorization: Bearer managementToken, body: JWE)
  V-->>I: 200 OK
  I-->>P: Viewer URL (#shlink:/…) + scannable QR code
```

## Publishing your own copy

1. Fork `https://github.com/HueMan1204/PatientCareApp` (keeping `.nojekyll`).
2. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and click **Save**.
3. Wait 1–2 minutes, then open `https://<owner>.github.io/<repo>/launch.html`.

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
