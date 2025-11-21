# System Architecture

## Mobile Application
- Presents BOLO and SUNO workflows
- Records and plays audio
- Enforces script rules
- Manages skip/report logic
- Tracks progress (5/25)
- Loads `.env.*` files
- Handles OTP login and token storage
- Sends submission payloads to backend

## Backend (FastAPI)
- Stateless
- Queue endpoints: 5-item (contribute), 25-item (validate)
- Stores BOLO audio and SUNO text
- Performs schema/script validation
- Uses environment variables for storage paths
