# Voice Agent POC (Twilio + Vertex AI)

AI-powered customer support voice agent for e-commerce workflows.

This project uses:
- Twilio Voice webhooks for call handling
- Flask for webhook endpoints
- Vertex AI Gemini (`gemini-2.0-flash`) for intent detection and responses
- Guardrails AI for toxic/profanity/malicious-intent checks
- In-memory session management + dummy order backend for authentication/refund flow

## Features

- LLM-driven call conversation (no hardcoded fallback responses)
- Authentication flow using order ID + phone last digits
- Order status and refund handling with dummy data
- Guardrails validation before LLM processing
- Twilio `<Gather>` speech input loop for phone conversations

## Project Structure

- `twilio_app.py` - Flask app + Twilio webhook routes
- `llm_handler.py` - Vertex AI initialization + response generation
- `guardrails_handler.py` - Input safety and validation checks
- `auth_handler.py` - Multi-step authentication flow
- `session_manager.py` - Session and conversation state
- `data_store.py` - Dummy customer/order data
- `speech_handler.py` - Optional local STT/TTS helper utilities

## Prerequisites

- Python 3.10+
- Twilio account + phone number
- Google Cloud project with Vertex AI enabled
- Service account JSON with Vertex AI permissions
- ngrok (for exposing local Flask webhook)

## Setup

1. Create and activate virtual environment (Windows PowerShell):

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

3. Create `.env` in project root using the template below.

## Environment Variables

Create a `.env` file with:

```dotenv
# Twilio
TWILIO_ACCOUNT_SID=your_twilio_account_sid
TWILIO_AUTH_TOKEN=your_twilio_auth_token
TWILIO_PHONE_NUMBER=+1234567890

# Vertex AI
VERTEX_AI_SERVICE_ACCOUNT_JSON=vertex-ai.json
VERTEX_AI_PROJECT_ID=your_gcp_project_id
VERTEX_AI_LOCATION=us-central1

# Optional (used by speech_handler.py)
GOOGLE_APPLICATION_CREDENTIALS=google-credentials.json
```

## Guardrails Validator Setup (Recommended)

`guardrails_handler.py` uses hub validators. Install once after dependencies:

```powershell
guardrails hub install hub://guardrails/toxic_language
guardrails hub install hub://guardrails/profanity_free
```

If not installed, the app falls back to basic keyword checks.

## Run Locally

1. Start Flask app:

   ```powershell
   python twilio_app.py
   ```

2. In another terminal, expose port 5000:

   ```powershell
   ngrok http 5000
   ```

3. In Twilio Console, set your Voice webhook to:

   ```
   https://<your-ngrok-domain>/incoming_call
   ```

4. Call your Twilio number and test the flow.

## Notes

- Current backend data is in-memory dummy data from `data_store.py`.
- Do not commit credential files (`.env`, service account JSON files).
- For production, replace dummy store/session logic with persistent storage.
