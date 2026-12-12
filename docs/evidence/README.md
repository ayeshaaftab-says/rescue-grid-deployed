# Evidence — RescueGrid by TheResque

Screenshots that show the Google tools used to build RescueGrid.

| File | What it shows | Status |
|---|---|---|
| `ai-studio-key.png` | Google AI Studio API key page (key hidden) used for the Gemini API | _to add_ |
| `ai-studio-prompt.png` | The IntakeAgent triage instruction run in Google AI Studio on an Urdu report | _to add_ |
| `stitch.png` | Google Stitch design of the three screens (prompt: [../STITCH_PROMPT.md](../STITCH_PROMPT.md)) | _to add_ |
| `antigravity.png` | A change made in Google Antigravity | _optional_ |

## AI Studio prompt test

1. Open https://aistudio.google.com and start a new chat prompt.
2. Paste the contents of [ai-studio-prompt.txt](ai-studio-prompt.txt) into **System instructions**.
3. Paste this report as the user message:

   > Assalam o alaikum, hum school ki chhat par hain, baara log hain, paani seene tak hai, do hamla aurtein hain. Jaldi madad bhejein.

4. Run it. Gemini should reply with JSON (water level, rooftop, people count 12, vulnerable: pregnant, severity, English and Urdu summaries).
5. Screenshot the result as `ai-studio-prompt.png`.
