# Ahoora Tel Voice Assistant
This branch replaces the existing static chatbot with a Persian voice/text widget. It does not modify the production .NET site or create real bookings.
## Backend
.NET 8 standalone service (or merge the endpoint and registrations into the production ASP.NET Core project). Run with environment variables:
- OPENAI_API_KEY: server-side project secret, never commit or expose in JS.
- AHOORA_VOICE_ENABLED=true (disabled by default).
- AHOORA_VOICE_ORIGIN=https://ahuratell.com (exact actual HTTPS frontend origin, no trailing slash; localhost for development).
- AHOORA_VOICE_MODEL=gpt-realtime-2.1-mini (optional).
Run: dotnet run --project voice-backend/AhooraVoice.csproj
Reverse proxy POST /api/ahvoice/session from the actual frontend host to this service; do not expose the service directly. Configure trusted forwarded headers / proxy allowlist if per-IP rate limiting is needed. Origin validation is not authentication. Before public enablement, enforce authenticated or CAPTCHA-protected session creation, per-user and global spend/session quotas, provider-side session lifecycle limits, and API project billing alerts; the frontend three-minute timer is not an enforceable server quota. 
## Frontend
Copy assets/js/chatbot.js to the production static assets; call AhooraChat.mount() after DOM ready (the repository layout already mounts the old module). Set window.AHOORA_VOICE_CONFIG before mount to actual verified routes: endpoint, bookingUrl, batteryUrl, servicesUrl, accountUrl, contactUrl. Never use preview routes on production without verification.
Browser fallback is intentionally FAQ-only and depends on browser Persian recognition/synthesis support; audio may be processed by browser provider. The realtime voice sends microphone audio to OpenAI after the customer explicitly starts. No recording storage is implemented. Update production privacy notice and review regional API availability before deployment.
## Acceptance checks before release
1. Verify actual production routes and .NET integration; do not use preview seed data as real business facts.
2. Verify disabled/no-key returns 503; wrong origin 403; oversized 413; valid SDP succeeds with authorized key.
3. Safari iOS and Chrome Android/Desktop: grant/deny mic, hear Persian response, interrupt, mute, close, navigate, switch tab, and verify tracks stop.
4. Ask price, booking, warranty and current availability; never fabricate. Confirm booking CTA opens the actual form and never asserts confirmation.
5. Validate rate limits, spend caps, server-side termination, and network connectivity from target users.
6. Do not merge or deploy before end-to-end tests.
API reference: https://developers.openai.com/api/docs/guides/voice-webrtc?voice-api=realtime
