

# **AI4I – Contribute**


## **Overview**

AI4I-Contribute is an open-source Digital Public Good that enables crowdsourcing of voice, text, and translation samples to build high-quality multilingual datasets. It offers ready-to-use user experience flows supported by mock APIs, making it easy for Adopters to connect their backend systems and rapidly develop Android mobile applications.
It consists of three components:

* **BOLO** – Speech Recording & Validation
* **SUNO** – Speech Transcription & Validation
* **LIKHO** - Text Translation & Validation

Note: Currently, the user experience flows reflect the branding of one of our adopters, Bhashini. Neutral branding support—allowing each adopter to apply their own brand is under development and will be released soon.

---

## **System Architecture**

This DPG is composed of a **Flutter Mobile Application** and **Backend Specification**.

### **Mobile Application**

* Presents BOLO, SUNO and LIKHO components
* Records audio (BOLO) and plays audio (SUNO), translates text (LIKHO)
* Enforces script rules for transcription and translations
* Manages skip/report flow
* Tracks session progress (5/25 submissions)
* Loads environment files (`.env.*`)
* Handles OTP login & token storage
* Sends all submission payloads to backend endpoints

### **Backend Specification**

* Stateless – holds no session memory
* Queue endpoints return:

  * **5 items** for contribute
  * **25 items** for validate
* Submission endpoints accept:

  * BOLO audio
  * SUNO transcription
  * LIKHO translations
  
* Skip/report endpoints simply acknowledge
* Storage directories hold uploaded audio/text
* Performs minimal schema and script validation
* Uses environment variables for storage configuration

---

## **BOLO Component**

The **BOLO Component** is responsible for collecting speech recordings.

### **Workflow (5-item Contribution)**

1. Select **BOLO** and language
2. Backend returns **5 prompts**
3. User records audio
4. Re-record / playback / retry allowed
5. **Submit = counts**
6. **Skip/Report = replace item**
7. Session completes after **5 valid submissions**

### **Workflow (25-item Validation)**

1. Select **BOLO** and language
2. Backend returns **25 prompts**
3. User listens to the audio and compares to the given text
4. If the audio matches the text, mark as correct
5. If Audio does not match the text, the user selects "needs change" and records correct audio.
6. Re-record / playback / retry allowed
7. **Submit = counts**
8. **Skip/Report = replace item**
9. Session completes after **25 validations**

---

## **SUNO Component**

### **Transcription (5 items)**

* Listen to audio
* Type transcription in the **correct script**
* Skip/report supported
* Complete after **5 submissions**

### **Validation (25 items)**

* Listen + review existing transcription
* Mark **Correct** or **Needs Change**
* Script rules strictly enforced
* Skip/report supported
* Complete after **25 submissions**

---

## **Likho Component**

### **Translations (5 items)**

* Read the text in the first chosen language
* Type translation in the second language using the **correct script**
* Skip/report supported
* Complete after **5 submissions**

### **Validation (25 items)**

* Read + review existing translation
* Mark **Correct** or **Needs Change**
* Script rules strictly enforced
* Skip/report supported
* Complete after **25 submissions**

---

## **Session Logic**

#### **Contribution**

* **5 required submissions**

#### **Validation**

* **25 required submissions**

#### **Skips**

* Do **not** count
* Backend does **not track**
* App must fetch a replacement

#### **Reports**

* Do **not** count
* Item is removed

#### **Session-Complete Payload**

* `completed_items`
* `count`
* `module`
* `language`

---

## **Backend Behavior**

### **Queue**

* BOLO Contributions: **5 prompts**
* BOLO Validations: **25 items**
* SUNO Transcription: **5 items**
* SUNO Validation: **25 items**
* LIKHO Translation: **5 items**
* LIKHO Validation: **25 items**

### **Submission**

* BOLO audio → stored in `uploads/audio`
* SUNO transcription → stored in text directories
* LIKHO translation → stored in text directories
* Validation corrections → saved

### **Skip / Report**

* Acknowledge only
* No state retained

---

## **Setup Guide**

### **Mobile**

* Install Flutter
* Run: `flutter pub get`
* Configure environment files
* Run app: `flutter run` or build APK
* Enable mic + audio permissions

### **Backend**

* Install dependencies:

  ```bash
  pip install -r requirements.txt
  ```
* Configure `.env` storage paths
* Create upload folders
* Start server:

  ```bash
  uvicorn main:app --reload
  ```

---

## **Demo Videos**
* Demo Video for Bolo Component: https://youtu.be/_0KqImO7GMs
* Demo Video for Suno Component: https://youtu.be/a7CDnNdd8Lg
* Demo Video for Likho Component: https://youtu.be/90yEsMA6BOw

## **Glossary**

| Term                  | Meaning                                             |
| --------------------- | --------------------------------------------------- |
| **Contribution**      | BOLO/SUNO/LIKHO submission session                  |
| **Validation**        | Review or correction session                        |
| **Prompt**            | BOLO text to be recorded                            |
| **Audio Item**        | SUNO audio clip                                     |
| **Skip**              | Does not count; must be replaced                    |
| **Report**            | Removes item; does not count                        |
| **Session**           | Batch of 5 or 25 items                              |
| **Script Validation** | Ensuring transcription uses correct language script |
| **Queue**             | Data batch sent from backend                        |

---

## **FAQ**

#### **Q: Why 5 items?**

**A:** Workflow requirement for contribution sessions.

#### **Q: Why 25 validations?**

**A:** Ensures enough validation density for reliability.

#### **Q: Do skips count?**

**A:** No.

#### **Q: Do reports count?**

**A:** No.

#### **Q: Does backend track session progress?**

**A:** No — progress is tracked fully by the mobile client.

#### **Q: Why enforce script rules?**

**A:** To ensure transcription matches the chosen language.

---

