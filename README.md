# Patient Care Smart App

A provider-facing SMART on FHIR clinical dashboard that helps physicians and care teams search patients by name or age, filter separated clinical records by Date of Service (DOS), visualize longitudinal disease progression, manage a weekly or monthly provider appointment calendar with `.ics` reminders, and share an encrypted International Patient Summary (IPS) via a SMART Health Link QR code. It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds **synthetic patients only**.

- **App:** https://hueman1204.github.io/PatientCareApp/launch.html
- **Repository:** https://github.com/HueMan1204/PatientCareApp

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | `https://hueman1204.github.io/PatientCareApp/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No launcher setup is needed: `launch.html` already contains the sandbox settings. |
| Launch mode | Provider standalone launch (`launch_type: "provider-standalone"` encoded in `simConfig`) |
| Settings to enter | None. All configuration is public and already in `launch.html` (see Requirement 3). |

Steps:

1. Open the first URL above. The page shows **"Starting provider sign-in…"** with the Patient Care Smart App emblem and redirects to the SMART sandbox.
2. On **Practitioner Login**, choose any practitioner from the dropdown and select **Login**. The sandbox accepts any password for its demo users.
3. On **Authorize App Launch** (if prompted), review the requested permissions and select **Approve**.
4. The browser returns to `index.html`. **Success:** the top bar displays **Patient Care Smart App**, the signed-in Practitioner's name badge, **Sign out**, and two top navigation tabs: **Patient Care & Charts** and **Provider Appointment Calendar**.
5. Search and select a patient: in **1. Find & Select Patient**, type a name (for example `Smith`) or an age/range (for example `50` or `30-60`) and select **Search**, or pick any patient from the initial directory and select **View Chart**.
6. Review trends and DOS-filtered records:
   - In **2. Clinical & Disease Progression Chart**, pick any vital sign or lab metric from the dropdown to view its longitudinal line chart across Dates of Service.
   - In **3. Filter All Clinical Records by Date of Service (DOS)**, check or uncheck DOS chips (or use **Select All DOS**, **Latest DOS Only**, and **Clear All**) to filter Encounters, Problems, Allergies, Medications, Immunizations, Vital Signs, and Lab Results together.
7. Schedule a follow-up and check the calendar: in **4. Schedule Follow-up & Reminders**, choose a date/time, enter a clinical note, and select **Book Appointment**. An upcoming reminder banner appears with a **Download .ics Reminder** button, and the appointment syncs to the **Provider Appointment Calendar** tab (where you can switch between **Week View** and **Month View**, and click any appointment to jump to that patient's chart).
8. Share the summary: at the bottom in **5. Share International Patient Summary (SMART Health Link)**, select **Create SMART Health Link & QR Code** and scan the QR code with a phone or open the generated link.

If sign-in shows an error, select **Retry Sign-In** on `launch.html` or close the tab and start again from step 1.

## Requirement 1: Working app and clear purpose

**Who it is for:** outpatient physicians, nurse practitioners, and clinical care coordinators.
**Problem:** preparing for or conducting a patient visit typically forces clinicians to click through disconnected EHR screens where vital signs and lab results are mixed together, historical Dates of Service (DOS) are hard to isolate to a single visit, longitudinal disease trends are buried in text rows, and follow-up scheduling lives in a separate calendar tool.
**What the user can do:**

- Search across sandbox patients by **Patient Name** and/or **Age or Age Range** (such as `45` or `30-60`).
- Visualize longitudinal disease and vital-sign progression across all DOS dates on an interactive **Chart.js** trend chart (supporting both single-value observations and multi-component readings like Systolic and Diastolic Blood Pressure).
- Filter **all seven separated clinical cards**—Encounters/Visits, Problems/Conditions, Allergies & Intolerances, Medications, Immunizations, Vital Signs, and Lab & Diagnostic Results—by checking one or more **DOS checkboxes**.
- Schedule follow-up appointments with configurable reminder lead times (`1h`, `24h`, `48h`), export `.ics` calendar alarms, and review the signed-in clinician's schedule in a dedicated **Provider Appointment Calendar** tab supporting **Week View** and **Month View**.
- Package the open patient's record into an **International Patient Summary (IPS)** Document Bundle and share it via an encrypted **SMART Health Link** and QR code.

**Changes from the starter app:** the starter was a patient-facing standalone app (`My summary`) that loaded one signed-in patient's record into five plain lists and created a SMART Health Link. This app converts the workflow into a **provider standalone** portal (`Practitioner` login with `user/*.*` scopes), adds multi-patient search by name and age range, separates Vital Signs from Lab & Diagnostic Results, introduces unified DOS checkbox filtering across seven clinical sections, adds a longitudinal clinical progression chart, builds follow-up appointment booking with `.ics` reminders plus a Week/Month Provider Calendar tab, and applies a custom 3D UI styled around the Patient Care Smart App brand palette.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic data).

| Resource | Requests | Used for |
| --- | --- | --- |
| Practitioner | `GET {fhirUser}` (e.g., `Practitioner/{id}`) | Header badge naming the signed-in clinician, `Appointment.participant` linkage, and filtering the Provider Appointment Calendar |
| Patient | `GET Patient?_count=50&name=…&birthdate=le…&birthdate=ge…`, `GET Patient/{id}` | Patient search by name and age/birthdate bounds, directory rows, active chart banner, and IPS subject |
| Encounter | `GET Encounter?patient={id}&_count=100` | Encounters / Visits card and DOS visit dates |
| Condition | `GET Condition?patient={id}&_count=100` | Problems / Conditions card (with clinical status and DOS) and IPS Problems section (`11450-4`) |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=50` | Allergies & Intolerances card and IPS Allergies section (`48765-2`) |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=100` | Medications card (with prescription status and DOS) and IPS Medications section (`10160-0`) |
| Immunization | `GET Immunization?patient={id}&_count=50` | Immunizations card and IPS Immunizations section (`11369-6`) |
| Observation | `GET Observation?patient={id}&_count=250` | Separated into **Vital Signs** vs. **Lab & Diagnostic Results**, plotted on the progression line chart, and packaged into IPS Vital Signs (`8716-3`) and Results (`30954-2`) sections |
| Appointment | `GET Appointment?actor={patientId}&_count=50`, `GET Appointment?actor=Practitioner/{id}&_count=100`, `POST Appointment` | Patient appointment history, upcoming reminder banner, `.ics` export, and Provider Week/Month Calendar (with `localStorage` fallback when the public sandbox rejects writes) |

**How the resources relate:** the signed-in clinician's identity (`Practitioner/{id}`) is read from the OIDC `fhirUser` claim. Clinical resources link to the selected patient through `patient` or `subject` references (`Patient/{id}`), while `Appointment` links both `Patient/{id}` and `Practitioner/{id}` inside `Appointment.participant[].actor`. In `index.html`, `isVitalObservation()` inspects `Observation.category` (`vital-signs` vs. `laboratory`) and standard vital-sign LOINC codes to separate vitals from labs, while `getResourceDate()` normalizes clinical timestamps (`effectiveDateTime`, `period.start`, `occurrenceDateTime`, `authoredOn`, `onsetDateTime`, `recordedDate`) into `YYYY-MM-DD` DOS keys so `buildUnifiedDosCheckboxes()` filters every clinical section consistently.

**Code:** all FHIR calls are in `index.html`: `initProviderApp()` resolves `client.user.fhirUser`; `searchPatients()` queries `Patient` with `birthdate` range parameters and refines exact age client-side; `selectPatient()` and `searchByPatient()` retrieve the patient's chart concurrently with `Promise.all()`; `scheduleAppointment()` calls `fhirClient.create()` for `Appointment`; `loadProviderSchedule()` aggregates provider appointments for the Week/Month calendar.

## Requirement 3: SMART workflow and settings

Library: [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded from jsDelivr.

| Component | In this app |
| --- | --- |
| Launch type | **Provider Standalone** (and compatible with EHR launch if `iss` and `launch` query parameters are passed). Opened via `launch.html`, which encodes `simConfig` (`launch_type: "provider-standalone"`, `launch_prov: "1"`, `skip_login: false`) in Base64URL. It intentionally omits `launch/patient` so no single patient is locked at sign-in and the practitioner can search across patients and view their full calendar. |
| FHIR server base URL (`iss`) | `sandboxIss`, constructed as `https://launch.smarthealthit.org/v/r4/sim/{encodedSim}/fhir` (unless overridden by `?iss=`). `FHIR.oauth2.authorize()` queries `{iss}/.well-known/smart-configuration` to discover the authorization and token endpoints. |
| Client ID | `my_web_app`: public client identifier recognized by the SMART Health IT sandbox. It is not a secret. As a browser-only public client, the app uses **no client secret** and relies on PKCE (`code_verifier` / `code_challenge`) to secure the authorization code exchange. |
| Scopes | `openid fhirUser profile offline_access user/*.*` (with `launch` added only if an EHR launch token is present). `openid` and `fhirUser` return the ID token identifying the signed-in `Practitioner`; `user/*.*` grants provider-level access to search patients, read clinical resources across DOS, and read/create `Appointment` resources. |
| Redirect URI | `index.html`, resolved relative to `launch.html` (`https://hueman1204.github.io/PatientCareApp/index.html`), where the authorization server returns `?code=…&state=…`. |
| Starting authorization | `launch.html` clears any stale `sessionStorage`, constructs `authConfig`, and invokes `FHIR.oauth2.authorize(authConfig)`. The library generates PKCE parameters and `state`, stores them in `sessionStorage`, and redirects to the SMART sandbox login page. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`, which verifies `state`, exchanges the authorization `code` and `code_verifier` at the token endpoint for an `access_token`, and returns a `client` that attaches `Authorization: Bearer {access_token}` to subsequent FHIR requests. |

Flow: `launch.html` → SMART sandbox Practitioner Login & approval → redirect to `index.html?code=…&state=…` → PKCE token exchange → authenticated FHIR requests for patient charts and provider calendar. See the diagram below.

## Requirement 4: Accurate and understandable information

- Clinical timestamps are normalized to `YYYY-MM-DD` badges (`DOS: YYYY-MM-DD`, or `No DOS` if unrecorded), and lists are ordered from newest to oldest visit.
- Unrounded synthetic floating-point values (such as `68.24598685733501 mg/dL`) are rounded cleanly to at most two decimal places (`68.25 mg/dL`) via `roundNumber()` while keeping clinical units and multi-component groupings (such as Systolic / Diastolic Blood Pressure).
- Missing fields display explicit text (**"Name not recorded"**, **"gender not recorded"**, **"age not recorded"**), and empty filtered cards distinguish between **"None recorded on selected DOS"** and **"Check a DOS chip above to view records"** so filtered-out data is not confused with an absence of clinical history.
- Count badges on every clinical section header and on the Provider Appointment Calendar tab update live as filters or periods change.
- Plain-language status text reports search progress, chart emptiness, SHL encryption/hosting steps, authorization failures, and read-only sandbox fallbacks when saving appointments.

## Requirement 5: Responsible development

- **Synthetic data:** the application connects solely to the SMART Health IT R4 sandbox, which serves synthetic patient records. It must not be connected to production EHRs or real PHI without institutional security review and HIPAA-compliant hosting.
- **Secret protection:** no passwords, client secrets, or API tokens are stored in the repository. OAuth2 state and access tokens live only in the active tab's `sessionStorage` and are cleared when the user selects **Sign out** or launches a new session. When creating a SMART Health Link, the 32-byte AES-256-GCM key is generated in memory via `crypto.getRandomValues()` and placed after `#` in the viewer URL (`#shlink:/…`), keeping the decryption key out of HTTP server request logs.
- **Limitations:** patient directory searches fetch up to 50 matching records per query and `Observation` reads fetch up to 250 records per patient (IPS bundles include up to 15 vitals and 25 lab results to keep encrypted payloads compact); when the public SMART sandbox blocks `POST /Appointment` writes, new appointments fall back to browser `localStorage` so scheduling, `.ics` reminders, and the Week/Month Provider Calendar remain testable in that browser; SMART Health Links use the public demo service `api.vaxx.link` without passcode or expiration controls.

## Requirement 6: "Kill the Clipboard" feature

**Requirement 6: Not applicable.** Because Patient Care Smart App is a provider-facing clinical dashboard rather than a patient-facing app, the patient clipboard intake requirement does not apply. However, the app includes full **International Patient Summary (IPS)** generation (`ipsBundle()`) and encrypted **SMART Health Link** QR sharing (`createHealthLink()`) so clinicians can hand patients or referring providers a scannable digital summary instead of paper printouts.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Provider standalone entry point: clears prior `sessionStorage` state, encodes `simConfig`, and starts OAuth2/PKCE sign-in with `FHIR.oauth2.authorize()`. |
| `index.html` | Redirect target and main application: top workspace tabs, patient name/age search, Chart.js progression trends, unified DOS checkbox filter across 7 clinical cards, follow-up appointment booking with `.ics` reminders, Week/Month Provider Calendar, and IPS SMART Health Link QR generator. |
| `README.md` | Launch guide, architecture documentation, requirement mapping, and sequence diagram. |
| `.nojekyll` | Ensures GitHub Pages serves static assets without Jekyll processing (recommended on GitHub Pages). |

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
  L->>A: authorize(), provider-standalone simConfig, user/*.* scopes
  A-->>P: Practitioner Login + approve scopes
  A->>I: Redirect to index.html?code=…&state=…
  I->>A: FHIR.oauth2.ready() exchanges code for token (PKCE)
  A-->>I: access_token + id_token (fhirUser)

  Note over P,F: Workspace & Provider Calendar Load
  I->>F: GET Practitioner/{id} (from fhirUser)
  F-->>I: Practitioner resource
  par Patient Directory & Provider Schedule
    I->>F: GET Patient?_count=50 (& optional name / birthdate bounds)
    F-->>I: Patient Bundle
  and Provider Appointments
    I->>F: GET Appointment?actor=Practitioner/{id}&_count=100
    F-->>I: Appointment Bundle (+ merge localStorage bookings)
  end
  P->>I: Open Provider Appointment Calendar tab (Week / Month View)
  I-->>P: Render 7-day Week or Month schedule grid

  Note over P,F: Patient Chart, Progression Chart & Unified DOS Filter
  P->>I: Search by Name or Age & select View Chart
  I->>F: GET Patient/{id}, Encounter, Condition, AllergyIntolerance, MedicationRequest, Immunization, Observation, Appointment
  F-->>I: Patient clinical resources
  I->>I: Split Vital Signs vs. Lab Results, plot Chart.js trends, build DOS checkboxes
  P->>I: Toggle DOS checkboxes (Latest / Select All / Specific DOS)
  I-->>P: Filter all 7 separated clinical sections to checked DOS dates

  Note over P,F: Follow-up Appointment & .ics Reminder
  P->>I: Book follow-up date, clinical reason & reminder lead time
  I->>F: POST Appointment (fallback to localStorage if sandbox is read-only)
  I-->>P: Update reminder banner, .ics download & Provider Calendar

  Note over P,V: SMART Health Link (IPS)
  P->>I: Select Create SMART Health Link & QR Code
  I->>I: Build IPS Document Bundle (Problems, Allergies, Meds, Immunizations, Vitals, Results)
  I->>J: CompactEncrypt(Bundle), alg=dir, enc=A256GCM
  J-->>I: JWE + random 32-byte key
  I->>V: POST /api/shl {}
  V-->>I: { id, managementToken }
  I->>V: POST /api/shl/{id}/file (Authorization: Bearer managementToken, body: JWE)
  V-->>I: 200 OK
  I-->>P: Viewer link (shlink:/…) + scannable QR code
```

## Publishing your own copy

1. Fork `https://github.com/HueMan1204/PatientCareApp`, keeping `.nojekyll`.
2. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and save.
3. After a minute or two, open `https://<owner>.github.io/<repo>/launch.html`.

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
