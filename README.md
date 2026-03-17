# DIAGONOTE-
AI-powered medical scribe that listens to doctor-patient conversations in Hindi, English & Hinglish and instantly converts them into clean, structured clinical notes.

Built for Hackmatrix 2.0 · Single HTML file · No install needed

🚀 What It Does
Doctors spend 2–3 hours a day writing notes after consultations. Diagnovoice fixes that — record the conversation, and the AI handles the rest. It generates SOAP notes, checks drug interactions, creates a prescription slip, and lets you share everything on WhatsApp in one tap.

✨ Features

🎤 Live voice recording with real animated waveform
📝 Real-time transcription — words appear as you speak
🇮🇳 Hinglish support — handles Hindi, English & mixed speech
🤖 AI note generation — Claude API structures notes into SOAP format
🚨 Auto urgency triage — flags High / Medium / Routine priority
🔬 Smart highlighting — colour-codes symptoms, meds & vitals in transcript
📊 Quick vitals panel — enter BP, Temp, SpO₂, HR inline
⚠️ Drug interaction checker — warns about dangerous combinations
📄 Prescription slip — formatted Rx pad, ready to print
💬 WhatsApp share — sends full clinical summary in one tap
📦 JSON export — FHIR-ready structured data


🛠️ Tech Stack
FrontendHTML5, CSS3, Vanilla JavaScriptVoice & AudioWeb Speech API, Web Audio API, MediaRecorder APIAI EngineClaude API by Anthropic (claude-sonnet-4-20250514)FontsDM Sans + JetBrains Mono

📱 Running the App
bashgit clone https://github.com/yourusername/diagnovoice.git
cd diagnovoice
# Just open diagnovoice.html in Chrome — that's it
For AI note generation, add your Anthropic API key inside the fetch headers in diagnovoice.html. Without it, the app uses smart local fallback — the demo still works.
