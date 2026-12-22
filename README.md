# My Summary: SMART Patient App

A patient-facing SMART on FHIR app. A patient signs in, sees their health record in plain language, and can share it with a SMART Health Link and QR code.

- **Live app:** https://shawna2006.github.io/Smart-App/
- **Source code:** https://github.com/shawna2006/Smart-App
- **Demo video:** ADD YOUR YOUTUBE LINK HERE

All patients in this app are synthetic (made up). Do not enter real health information.

## Launch instructions

You do not need an account, a client ID, or any settings. Everything is already set in the code.

- **First URL to open:** https://shawna2006.github.io/Smart-App/
- **Sandbox:** SMART Health IT R4 sandbox (https://launch.smarthealthit.org). The app opens it for you.
- **Launch mode:** Patient standalone launch

1. Open https://shawna2006.github.io/Smart-App/ in a desktop browser.
2. Click **Sign in**. The browser goes to the sandbox's Patient Login page.
3. Choose a patient from the list. **Abdul Koepp** is a good choice because he has no allergy records, which shows how the app handles missing data.
4. Leave the password as it is. The sandbox accepts any password.
5. Click **Login**, then click **Approve** on the permissions page.
6. The browser returns to the app. Wait for "Loading your record…" to disappear.
7. Scroll to **SMART Health Link** and click **Create health link**.
8. Scan the QR code, or copy the link into a new tab.
9. Click **Sign out** when finished.

**A successful launch shows:** a page titled "My summary" with the patient's name, gender, birth date and age, then Problems, Allergies, Medications, Immunizations and grouped Results. After step 8, a separate viewer shows the same patient's International Patient Summary.

**If it does not load:** click Sign out, or open a private window, and start again from step 1.

| File | Purpose |
| --- | --- |
| `launch.html` | Starts SMART authorization with `FHIR.oauth2.authorize()` |
| `index.html` | Finishes authorization with `FHIR.oauth2.ready()`, requests FHIR data, shows the record, creates the health link |
| `health.html` | Checks that the site is online |
| `launch/launch.html` | Unused file from the starter app. Do not start here |

## Requirement 1: Working app and clear purpose

**Who it is for:** patients who want to read and share their own health record.

**Problem it addresses:** health records are full of technical test names and repeated results, and patients are often asked to write the same history again at each visit.

**What the user can do:** sign in, read their record, see the latest value of each test, open earlier values, and share the record with a link or QR code.

**What I changed from the starter app** (https://github.com/samoanGuy7/Smart-App):

| Starter app | This app |
| --- | --- |
| One long, ungrouped results list | Results grouped under headings such as Vital signs, Cholesterol and Blood count |
| Technical test names | Plain names, such as "HDL cholesterol" |
| Same test repeated through the list with no dates | One line per test with the latest value and date. Earlier values open underneath |
| Blood pressure showed no numbers | Shows systolic/diastolic, such as 130/86 mmHg |
| Up to 20 records of each type | Follows every page of records |
| No status on problems or medications | Shows active, resolved or stopped, with a date |
| A failed request showed "None recorded" | Shows "Could not load" |
| No warning about missing allergies | States that no records does not mean no allergies |

The sign-in flow and the first version of the health link came from the starter app. I used AI tools to help write and test the changes.

## Requirement 2: FHIR data retrieval and use

The app connects to the SMART Health IT sandbox, using FHIR R4. It only reads data.

| Resource | Request | How the app uses it |
| --- | --- | --- |
| Patient | `client.patient.read()` | Name, gender, birth date and age |
| Condition | `Condition?patient={id}` | Problems, with clinical status and start date |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Allergies |
| MedicationRequest | `MedicationRequest?patient={id}` | Medications, with status and date prescribed |
| Immunization | `Immunization?patient={id}` | Vaccines, with status and date |
| Observation | `Observation?patient={id}&_sort=-date` | Vital signs, labs, surveys and tobacco use |

**How they relate:** every other resource points back to the Patient. The app takes the patient ID from the authorized session (`client.patient.id`) and uses it in every search, so all results belong to the patient who signed in. The ID is never typed into the code.

**How the responses are used:** each search returns a Bundle. `search()` requests 100 records at a time and follows the next page until there are none. `placeResult()` matches each Observation's LOINC code to a group and a plain name. `showResults()` sorts by date and shows the newest value first. `resultValue()` reads `valueQuantity`, a coded value, text, or the systolic and diastolic components for blood pressure.

## Requirement 3: SMART workflow and settings

**Library:** `fhirclient` 3.0.1 (the SMART on FHIR JavaScript client).

| Setting | Value | What it means |
| --- | --- | --- |
| Launch type | Patient standalone | The patient starts from this app, not from inside an EHR. The server address is set in `launch.html`. The patient is chosen at sandbox login and returned with the access token |
| FHIR server (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/.../fhir` | The FHIR server to use. The middle part holds sandbox options, including patient standalone launch. The library reads the server's SMART configuration to find the authorization and token addresses |
| Client ID | `my_web_app` | A public name for this app. It is not a secret and does not give access to data. This sandbox accepts it without registration |
| Redirect URI | `https://shawna2006.github.io/Smart-App/index.html` | Where the browser returns after approval. The code says `index.html` and the library makes it a full URL. On a production server it must exactly match the registered address, so codes cannot be sent to another site |

**Scopes**

| Scope | Why it is requested |
| --- | --- |
| `launch/patient` | Asks the server to have a patient chosen and to return that patient's ID |
| `openid fhirUser` | Identifies the user who signed in. The app does not display this yet |
| `patient/Patient.read` | Read this patient's name, gender and birth date |
| `patient/Condition.read` | Read this patient's problems |
| `patient/AllergyIntolerance.read` | Read this patient's allergies |
| `patient/MedicationRequest.read` | Read this patient's medications |
| `patient/Immunization.read` | Read this patient's vaccines |
| `patient/Observation.read` | Read this patient's results |

The server may grant fewer scopes than the app asks for. If a scope is missing, that request is refused and the section shows "Could not load."

**Authorization, step by step**

1. The patient clicks **Sign in**, which opens `launch.html`.
2. `FHIR.oauth2.authorize()` finds the server's authorization address and sends the browser there with the client ID, scopes, redirect URI, a random `state` value and a PKCE challenge.
3. The patient logs in and approves.
4. The sandbox sends the browser back to `index.html` with a short-lived authorization `code` and the same `state`.
5. `FHIR.oauth2.ready()` matches the `state`, then sends the code and the PKCE verifier to the token address and receives an access token and the patient ID.
6. The app makes its FHIR requests. The library adds the token to each one in the `Authorization: Bearer` header.

The code is only a one-time ticket. The access token is what allows the app to read data.

## Requirement 4: Accurate and understandable information

- **Plain language:** common tests have everyday names and readable units.
- **Context:** results show a date. Problems and medications show a status, so a stopped medicine does not look current.
- **Nothing on file:** the section says "None recorded." Allergies say: "No allergy records were found. This does not mean you have no allergies."
- **Request failed:** the section says "Could not load," which is different from having no records.
- **Missing fields:** the page says "Not recorded," "status not recorded" or "date not recorded" instead of guessing.
- **Unknown tests:** any test without a plain name keeps its original name and appears under an "Other" group, so it is not hidden.

**Data limitations**

- The record comes from one server and may be incomplete.
- The app does not show normal ranges or say whether a result is high or low.
- Values are rounded for reading. The shared summary keeps the original values.
- The social needs survey shows only household income and household size. The other answers are not displayed on the page.
- Similar tests with different LOINC codes, such as glucose and whole blood glucose, are listed separately.

## Requirement 5: Responsible development

**Synthetic data:** the app is set up for the SMART Health IT sandbox, whose patients are made up. No real patient data is used in the app, this repository or the video.

**Secret protection:** this is a public browser app, so it has no client secret. Anything in its code can be seen by anyone, so no passwords, tokens or keys are stored in the repository. The access token is created at sign-in and kept in the browser's session storage for that tab. **Sign out** clears it. The app uses PKCE to protect the authorization code.

**App limitations**

- It is a learning demo, not a medical device, and it does not give medical advice.
- It is set up for one sandbox and has not been tested with a real EHR or patient portal.
- It does not request a refresh token, so the patient signs in again when access expires.
- Sign out clears this app's session only. It does not cancel the token on the server.
- It depends on outside services for sign-in, code libraries and health link hosting.

## Requirement 6: Kill the Clipboard feature

**What it shares:** an International Patient Summary (IPS) style document with the patient's details, problems, allergies, medications, immunizations and results. It includes full survey answers, even those not displayed on the page.

**How it works**

1. The app puts the FHIR resources it already loaded into one document Bundle.
2. The browser creates a random key and encrypts the document with A256GCM.
3. Only the encrypted file is uploaded to the public demo server at `api.vaxx.link`.
4. The app builds a SMART Health Link that holds the file's address and the key, and shows it as a link and QR code.
5. The recipient scans the code. The viewer at `viewer.tcpdev.org` downloads the file, decrypts it and shows the summary.

**How it reduces repeated entry:** the patient shows one code instead of writing their history on a clipboard again. The information is structured FHIR data, so a receiving system could import it instead of retyping it.

**What works now:** creating the summary, encrypting it, making the link and QR code, and opening it in the viewer.

**Planned improvements**

- Let patients choose which sections to share
- Add a passcode, an expiry date and a way to cancel a link
- Check the document against the official IPS validator
- Use a private hosting service instead of the public demo server

Anyone who has the link or QR code can open the summary, so it must only be used with synthetic data.
