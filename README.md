# SHAKTI AI Voice Assistant (Android APK)

Ek multilingual, self-improving AI voice assistant Android app (Kotlin + Jetpack Compose, Jarvis + Hermes style) jo voice control, phone automation, app automation, extensible **Skills (`SKILL.md`)**, aur autonomous code-write/run/fix loop support karta hai.

## Features
- **Skills System (NEW):**
  - Bundled `skills/find-skills/SKILL.md` (pre-installed & enabled).
  - Live GitHub repo browser & installer pre-configured with `https://github.com/alirezarezvani/claude-skills.git`.
  - **Skills tab** se koi bhi skill sync, search, install, toggle ON/OFF ya remove kar sakte hain.
  - AI agent khud bhi `list_skills`, `search_remote_skills`, aur `install_skill` tools use kar sakta hai.
- **Multilingual Voice (STT + TTS):** Gujarati (`gu-IN`), Hindi (`hi-IN`), Hinglish, English (`en-IN`, `en-US`), Bengali, Marathi, Tamil, Telugu, Kannada, Malayalam, Punjabi, Urdu, Odia, Assamese, Sanskrit, plus world languages (Spanish, French, German, Japanese, Korean, Arabic, Chinese, Russian, Portuguese, etc.).
- **Multi-Provider AI Brain:**
  - **Google Gemini** (`gemini-2.5-flash` / `gemini-2.0-flash`)
  - **OpenAI** (`gpt-4o-mini` / `gpt-4o`)
  - **Groq** (`llama-3.3-70b-versatile`)
  - **OpenRouter** (`meta-llama/llama-3.3-70b-instruct:free`, etc.)
  - **Custom OpenAI-Compatible URL** (Ollama, Local LLM, FreeLLMAPI, etc.)
- **Self-Improving Memory (Hermes-style):** App automatically learns user preferences, facts, and successful error fixes, storing them locally and recalling them in future prompts.
- **Phone & App Automation:**
  - `JarvisAccessibilityService` for clicking by text, typing, scrolling, swiping, Back, Home, Recents, and reading screen state.
  - Built-in shortcuts/intents for **WhatsApp**, **Telegram**, **Instagram**, **Facebook**, **Web Browser**, YouTube, Phone Calls, Flashlight, and Settings.
- **Autonomous Code-Fix Loop:**
  - LLM writes code -> executes in **In-app JS Sandbox** (zero setup) or **Termux Bridge** (`termux-bridge/bridge_server.py`) -> captures output/errors -> automatically retries and fixes errors up to N loops -> saves learned fixes to memory!
- **Clean Sci-Fi UI:** Animated Voice Orb, Chat & Agent Action Logs, Code Lab, Memory Viewer, and Settings.

## APK Kaise Banayein (GitHub Actions — Zero Local SDK)
1. Is folder ko ek naye GitHub repository me push karein:
   ```bash
   cd jarvis-hermes-android
   git init
   git add .
   git commit -m "Initial Jarvis Hermes Android app"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/<REPO>.git
   git push -u origin main
   ```
2. GitHub repo ke **Actions** tab me jayein — `Build Android APK` workflow automatically chalega.
3. Build complete hone par **Artifacts** section se `shakti-debug-apk` download karke unzip karein aur `.apk` phone me install karein.

## Optional: Termux Bridge (Real Python / Node / Bash Code Execution)
Code Lab me real Python/Node/Bash chalane ke liye Termux me ye chalayein:
```bash
python3 termux-bridge/bridge_server.py
```
Phir app ke **Settings** tab me Termux Bridge URL `http://127.0.0.1:8765` enabled rakhein.

## Accessibility Service Enable Karna
Phone control aur cross-app UI automation ke liye:
`Settings → Accessibility → Installed apps → SHAKTI Phone Control → On`
