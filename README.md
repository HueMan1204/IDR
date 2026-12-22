# Patient Care Smart App

A provider-facing SMART on FHIR clinical dashboard that helps outpatient clinicians search patients by name or age, isolate separated clinical records by Date of Service (DOS), visualize longitudinal disease progression, manage a weekly or monthly provider appointment calendar with `.ics` reminders, and share an encrypted International Patient Summary (IPS) via a SMART Health Link QR code. It runs as static files on GitHub Pages against the SMART Health IT R4 sandbox, which holds **synthetic patients only**.

- **App:** https://hueman1204.github.io/PatientCareApp/launch.html
- **Repository:** https://github.com/HueMan1204/PatientCareApp

## Launch instructions

| Item | Value |
| --- | --- |
| Exact starting URL | `https://hueman1204.github.io/PatientCareApp/launch.html` |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). No manual launcher setup is needed: `launch.html` already contains the sandbox settings. |
| Launch mode & test account | Provider standalone launch (sandbox launch type 2). Any demo practitioner in the sandbox dropdown works, and **any password** (or leaving the password as pre-filled) is accepted. |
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

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/…/fhir` (FHIR R4, synthetic Synthea data).

| Resource | Example Request(s) | What the app does with the response |
| --- | --- | --- |
| Practitioner | `GET Practitioner/{id}` (via `client.user.fhirUser`) | Reads the signed-in provider's name and resource type for the top header badge, links booked appointments to the practitioner, and scopes the Provider Appointment Calendar. |
| Patient | `GET Patient?_count=50&name=a&birthdate=le1996-12-21&birthdate=ge1965-12-21`<br>`GET Patient/{id}` | Populates the searchable patient directory , renders the **Active Patient Chart** demographics banner. |
| Encounter | `GET Encounter?patient={id}&_count=100` | Renders visit types, statuses, and dates in the **Encounters / Visits** card and contributes visit dates to the unified DOS checkboxes. |
| Condition | `GET Condition?patient={id}&_count=100` | Populates the **Problems / Conditions** card (showing condition name, clinical status such as `[active]`, and DOS badge). |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}&_count=50` | Populates the **Allergies & Intolerances** card filtered by DOS and builds the IPS Allergies section (`48765-2`). |
| MedicationRequest | `GET MedicationRequest?patient={id}&_count=100` | Populates the **Medications** card (medication display name, order status, and DOS badge). |
| Immunization | `GET Immunization?patient={id}&_count=50` | Populates the **Immunizations** card (vaccine name and administration DOS). |
| Observation | `GET Observation?patient={id}&_count=250` | Separates records into the **Vital Signs** and **Lab & Diagnostic Results** cards, plots numbers on the **trend chart**, and adds them to the IPS summary. |
| Appointment | `GET Appointment?actor={patientId}&_count=50`<br>`GET Appointment?actor=Practitioner/{id}&_count=100`<br>`POST Appointment` | Shows past and upcoming visits, displays the **next appointment reminder** with `.ics` download, and fills the **Provider Calendar** (saving in browser storage if the sandbox is read-only). |

**How resources connect in code (`index.html`):** Every clinical record links to `Patient/{id}`. When you pick a patient, `selectPatient()` loads all their records at the same time. Then `getResourceDate()` finds the visit date (DOS) on each record so the app can sort them newest-first and filter them using the `YYYY-MM-DD` checkboxes.

## Requirement 3: SMART workflow and settings

**SMART Library:** [`fhirclient.js` v3.0.1](https://docs.smarthealthit.org/client-js/) loaded from jsDelivr (`FHIR.oauth2.authorize` and `FHIR.oauth2.ready`).

| Setting / Step | In This App |
| --- | --- |
| Launch type | **Provider Standalone** (`launch_type: "provider-standalone"` saved inside `launch.html`). It also works with EHR launch if `?iss=` and `?launch=` are in the URL. It does not ask for `launch/patient` at login, so the doctor can search across all patients. |
| FHIR server URL (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{encodedSim}/fhir` (built in `launch.html`, unless `?iss=` is passed in). |
| Client ID | `my_web_app` — a public ID for the SMART sandbox. This is a browser app with **no client secret**; it uses PKCE to keep login safe. |
| Scopes | `openid fhirUser profile offline_access user/*.*` (plus `launch` for EHR launches):<br>• `openid` & `fhirUser`: tell the app which `Practitioner/{id}` signed in.<br>• `profile`: gets basic user details.<br>• `offline_access`: asks for a refresh token if supported.<br>• `user/*.*`: lets the signed-in provider search patients, read clinical records, and save new `Appointment` records. |
| Redirect URI | `index.html` (`https://hueman1204.github.io/PatientCareApp/index.html`). |
| Sign-in & token steps | 1. **Start (`launch.html`):** Clears old session data and calls `FHIR.oauth2.authorize()`. The library finds the sandbox login URLs, creates a PKCE security key and `state`, saves them in `sessionStorage`, and sends the browser to the sandbox.<br>2. **Login (Sandbox):** The provider signs in and clicks **Approve**. The sandbox sends the browser back to `index.html?code=…&state=…`.<br>3. **Get Token (`index.html`):** `FHIR.oauth2.ready()` checks `state` and trades the `code` + PKCE key for an `access_token`.<br>4. **API Calls:** Every `fhirClient` request sends `Authorization: Bearer <access_token>` to the FHIR server. |

## Requirement 4: Accurate and understandable information

- **When data is missing or empty:**
  - Missing patient info shows clear text like `"Name not recorded"`, `"gender not recorded"`, `"DOB: not recorded"`, or `"age not recorded"`.
  - Records without a date get a `"No DOS"` badge and a `"No DOS Recorded"` filter chip so they stay visible.
  - Empty clinical cards say **"No records returned for selected DOS (record may be incomplete)"**. This reminds the doctor that an empty response does not prove the patient has no allergies or conditions.
  - If a patient has no number values to graph, the chart shows: *"No numeric observations available to plot for this patient."*
- **When a request fails:**
  - Sign-in or patient loading errors show a plain-language red message (`#error`). On `launch.html`, **Retry Sign-In** and **Back to Dashboard** buttons appear.
  - Failed patient searches show `"Search failed: <reason>"` under the search box.
  - If one clinical section fails to load, `searchByPatient()` catches it so the rest of the patient's chart still works.
  - If the public sandbox blocks saving a new appointment (read-only), the app saves it in the browser and says: *"Appointment saved locally with reminder and synced to Provider Calendar."*
- **When only part of the record is shown:**
  - Patient search loads up to **50 patients** (`_count=50`) and says `"Showing N patient(s)."`
  - Each patient chart loads up to **100** encounters, conditions, and medications; **50** allergies, immunizations, and appointments; and **250** observations.
  - The QR Health Link packs up to the **15 newest vitals** and **25 newest lab results** to keep the QR code small and easy to scan.
  - Long decimal numbers (like `68.245986 mg/dL`) are rounded to two decimals (`68.25 mg/dL`).

## Requirement 5: Responsible development

- **Test data (Synthetic Only):** All data comes from the public SMART Health IT R
```

## Publishing your own copy

1. Fork `https://github.com/HueMan1204/PatientCareApp` (keeping `.nojekyll`).
2. In **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, and click **Save**.
3. Wait 1–2 minutes, then open `https://<owner>.github.io/<repo>/launch.html`.

References: [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
