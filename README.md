# KyFHIR — My Health Summary

A patient-facing SMART on FHIR web application that empowers individuals to access their clinical health records, test sandbox allergy updates, and share an encrypted health summary via a scannable QR code. Built as static web files hosted on GitHub Pages, the app connects to the SMART Health IT R4 sandbox using synthetic patient records.

* **Live App (Launch):** https://fords41.github.io/KyFHIR/index.html
* **Repository:** https://github.com/fords41/KyFHIR

---

## Launch Instructions

* **Starting URL:** [`https://github.io`](https://fords41.github.io/KyFHIR/index.html)
* **Target Server:** SMART Health IT R4 Sandbox (`launch.smarthealthit.org`) — preconfigured in `launch.html`
* **Launch Mode:** Patient standalone launch (sandbox launch type `3`)
* **Configuration Required:** None; all public parameters are embedded in `launch.html`

### Step-by-Step Guide
1. Navigate to `https://github.io` to initiate the sign-in redirect.
2. On the **Patient Login** screen, select any synthetic patient profile from the sandbox list and log in.
3. On the **Authorize App Launch** prompt, review the requested read permissions and select **Approve**.
4. Once redirected to `https://github.io` (**My Health Summary**), verify that the six clinical sections load with the patient's data.
5. Under **Allergies and Intolerances**, select **Add Penicillin Test Allergy** to demonstrate adding a temporary sandbox record.
6. Under **SMART Health Link**, select **Create Health Link** to generate an encrypted International Patient Summary (IPS) and QR code for sharing.

---

## Requirement 1: Working App and Clear Purpose

* **Target Audience:** Patients and caregivers managing personal health data across care visits.
* **Problem Addressed:** Patients often arrive at new clinics without unified access to their medical histories, forcing them to fill out repetitive paper intake forms from memory.
* **Core Capabilities:**
  * View core demographics under **Patient Information**.
  * Review clinical lists across **Medical Problems**, **Allergies and Intolerances**, **Medications**, **Immunizations**, and **Observation Results**.
  * Trigger a sandbox demonstration feature that appends an unconfirmed, fictional penicillin allergy (mild rash) to test dynamic UI updates.
  * Package the patient's clinical summary into an encrypted IPS bundle and render a scannable **SMART Health Link** QR code.

---

## Requirement 2: FHIR Data Retrieval and Use

All clinical data is retrieved via standard `GET` requests from the SMART Health IT R4 sandbox (`https://smarthealthit.org…/fhir`) using the authorized patient context:

* **Patient (`Patient/{id}`):** Populates the **Patient Information** header with name, birth date, and identifiers.
* **Condition (`Condition?patient={id}`):** Populates the **Medical Problems** section.
* **AllergyIntolerance (`AllergyIntolerance?patient={id}`):** Populates **Allergies and Intolerances**, supplemented client-side when the demo penicillin allergy button is clicked.
* **MedicationRequest (`MedicationRequest?patient={id}`):** Populates the **Medications** list.
* **Immunization (`Immunization?patient={id}`):** Populates the **Immunizations** history.
* **Observation (`Observation?patient={id}`):** Populates **Observation Results** (vital signs and lab measurements).

---

## Requirement 3: SMART Workflow and Settings

The app uses `fhirclient.js` (v3.0.1) via jsDelivr to handle OAuth 2.0 and OpenID Connect authorization:

* **Launch Type:** Patient standalone (`3` in `launchOptions`), which prompts the sandbox to present a patient picker during authentication (`launch/patient`).
* **FHIR Server Base URL (`iss`):** Dynamically constructed in `launch.html` using Base64-encoded launch options pointing to `https://smarthealthit.org{encoded}/fhir`.
* **Client ID:** `my_web_app` — a public client identifier requiring no client secret, secured via PKCE (`code_verifier` and `code_challenge`).
* **Scopes Requested:** `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read`. All clinical scopes are strictly read-only for the single signed-in patient.
* **Redirect URI:** `https://github.io`, where `FHIR.oauth2.ready()` validates `state`, exchanges the authorization code for a bearer token, and initializes the FHIR client.

---

## Requirement 4: Accurate and Understandable Information

* **Patient-Friendly Organization:** Clinical resources are grouped under plain-language headings (**Medical Problems**, **Allergies and Intolerances**, **Medications**, **Immunizations**, **Observation Results**) rather than raw FHIR resource names.
* **Clear Test-Data Disclaimers:** The sandbox allergy feature explicitly labels the entry as test data only, noting that the mild rash reaction is fictional, unconfirmed, and must never be interpreted as a real clinical allergy.
* **Graceful Status Handling:** Sign-in errors on `launch.html` catch exceptions and display clear error text directly on the page, while empty clinical categories distinguish missing records from confirmed absence of conditions.

---

## Requirement 5: Responsible Development

* **Synthetic Sandbox Data Only:** Configured strictly against the public SMART Health IT sandbox; must never be connected to real patient EHR environments.
* **Zero Hardcoded Secrets:** No API keys, passwords, or client secrets exist in the repository. Access tokens live exclusively in browser `sessionStorage` and are cleared upon signing out.
* **Client-Side Encryption:** When generating a SMART Health Link, the IPS bundle is encrypted in the browser with the decryption key stored in the URL fragment (`#`), preventing the server from reading the payload.

---

## Requirement 6: "Kill the Clipboard" Feature

This app directly supports the **CMS "Kill the Clipboard"** initiative by giving patients portable, digital access to their health history:

* **International Patient Summary (IPS):** Aggregates the signed-in patient's demographics, problems, allergies, medications, immunizations, and observations into a standardized FHIR IPS document.
* **SMART Health Link & QR Code:** Encrypts the IPS payload and generates a shareable URL and QR code on `index.html`, allowing patients to present their clinical summary for instant provider scanning instead of filling out paper clipboards.

---

## Repository Files

* `launch.html` — Configures sandbox launch options and initiates `FHIR.oauth2.authorize()`.
* `index.html` — Handles token exchange (`FHIR.oauth2.ready()`), fetches FHIR resources, renders the health summary, runs the test allergy demo, and creates SMART Health Links.
* `health.html` — Verifies static GitHub Pages deployment.
* `.nojekyll` — Ensures GitHub Pages serves static HTML/JS files directly without Jekyll processing.

---

## Deploying Your Own Copy

1. Fork `fords41/KyFHIR` to your GitHub account, keeping `.nojekyll` in the root directory.
2. Open **Settings → Pages**, select **Deploy from a branch**, set the branch to `main` and folder to `/ (root)`, and save.
3. Update `redirectUri` in `launch.html` to point to `https://<your-username>.github.io/<your-repo>/index.html`.
4. Open `https://<your-username>.github.io/<your-repo>/launch.html` to test the launch flow.
