AI4I - Contribute Platform – BOLO & SUNO Wiki
Table of Contents
1. Overview
2. System Architecture
3. BOLO Module
4. SUNO Module
5. Session Logic
6. Backend Behavior
7. Setup Guide
8. Glossary
9. FAQ
 
1. Overview
The Contribute Platform is designed to collect high-quality speech data across multiple Indian languages. It consists of two main modules:
- BOLO: Speech Recording & Validation
- SUNO: Speech Transcription & Validation
Contribution sessions always require five successfully submitted items. Validation sessions always require twenty-five successfully validated items. Skips and reports never count toward session completion.
The system enforces strict language-script rules during transcription and validation to ensure text matches the selected language. The backend is stateless. The mobile app handles session counts, skips, replacements, and session-complete calls.
Across BOLO and SUNO, the user interaction model is consistent:
1. Select module
2. Select language
3. Receive a fixed batch (5 or 25)
4. Submit, skip, or report items
5. Complete the session after required submissions
 
2. System Architecture
The platform uses a Flutter mobile application and a FastAPI backend.
MOBILE APPLICATION
• Presents BOLO and SUNO workflows
• Records audio (BOLO) and plays audio (SUNO)
• Enforces script rules for transcription
• Manages skip/report flow
• Tracks session progress (5/25 submissions)
• Loads environment files (.env.*)
• Handles OTP login and token storage
• Sends all submission payloads to backend endpoints
BACKEND (FastAPI)
• Stateless – no session memory
• Queue endpoints provide 5-item (contribute) or 25-item (validate) batches
• Submission endpoints accept BOLO audio and SUNO text
• Skip/report endpoints acknowledge actions
• Storage directories hold audio and text outputs
• Minimal validation checks schema/script constraints
• Backend uses environment variables for storage paths
 
3. BOLO Module
BOLO collects speech recordings.
WORKFLOW (5-item contribution)
1. Select BOLO and language
2. Backend returns 5 prompts
3. User records audio
4. Re-record, playback, retry supported
5. Submit = counts
6. Skip/report = replace
7. Complete after 5 submissions
 
4. SUNO Module
SUNO: Transcription + Validation
TRANSCRIPTION (5 items)
• Listen to audio
• Type transcription in correct script
• Skip/report available
• Complete after 5 submissions
VALIDATION (25 items)
• Listen + review existing transcription
• Mark Correct or Needs Change
• Script rules enforced
• Skip/report allowed
• Complete after 25 submissions
 
5. Session Logic
Contribution = 5 required submissions
Validation = 25 required submissions
Skips:
• Do not count
• Backend does not track
• Requires replacement item
Reports:
• Do not count
• Removes item
Session-complete payload:
• completed_items
• count
• module
• language
 
6. Backend Behavior
QUEUE:
• BOLO: 5 prompts
• SUNO transcribe: 5 items
• SUNO validate: 25 items
SUBMISSION:
• BOLO audio stored under uploads/audio
• SUNO transcription stored in text directories
• Validation corrections saved
SKIP/REPORT:
• Acknowledge only
• No state retained
 
7. Setup Guide
MOBILE:
1. Install Flutter
2. flutter pub get
3. Configure env files
4. flutter run / build apk
5. Enable mic + audio permissions
BACKEND:
1. pip install -r requirements.txt
2. Configure .env storage paths
3. Create upload folders
4. Run with uvicorn main:app --reload
 
8. Glossary
Contribution – BOLO/SUNO submission
Validation – Review/correction
Prompt – BOLO text
Audio Item – SUNO input clip
Skip – Does not count
Report – Removes item
Session – 5 or 25 items
Script Validation – Language script enforcement
Queue – Data batch
 
9. FAQ
Q: Why 5 items?
A: Workflow requirement.
Q: Why 25 validations?
A: Ensures reliability.
Q: Do skips count?
A: No.
Q: Do reports count?
A: No.
Q: Does backend track?
A: No, client tracks.
Q: Why script enforcement?
A: To ensure only script of specified language is accepted.
