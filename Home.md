# **AI4I – Contribute**

## **Overview**

AI4I-Contribute is an open-source Digital Public Good that enables crowdsourcing of voice, text, and translation samples to build high-quality multilingual datasets. It offers ready-to-use user experience flows supported by mock APIs, making it easy for Adopters to connect their backend systems and rapidly develop Android mobile applications.
It consists of four components:

* **BOLO** – Text Narration & Validation
* **SUNO** – Speech Transcription & Validation
* **LIKHO** – Text Translation & Validation
* **DEKHO** – Image Transcription and Validation

Note: Currently, the user experience flows reflect the branding of one of our adopters, Bhashini. Neutral branding support—allowing each adopter to apply their own brand is under development and will be released soon.

---

## **System Architecture**

This DPG is composed of a **Flutter Mobile Application** and **Backend Specification**.

### **Mobile Application**

* Presents BOLO, SUNO, LIKHO and Dekho components
* Records audio (BOLO) and transcribes audio (SUNO), translates text (LIKHO) and transcibes image (DEKHO)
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
  * DEKHO transcriptions

* Skip/report endpoints simply acknowledge
* Storage directories hold uploaded audio/text
* Performs minimal schema and script validation
* Uses environment variables for storage configuration