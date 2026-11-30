# Folio — Android PDF workspace

Folio is a native Android app for opening PDFs, reading pages, adding text notes and exporting an annotated copy. AI Studio connects to an Ollama server or an OpenAI-compatible chat-completions API; the app does not include or download a model. You can ask it to work with text you paste or, on Android 15+ devices that support PDF text extraction, text extracted from the open PDF.

## Build

Open this folder in Android Studio Ladybug or newer, let it sync, then run the `app` configuration on an Android 8.0+ device or emulator. The project uses Android Gradle Plugin 8.7.3 and compile SDK 35. An Android SDK and Gradle installation are required; no generated APK is checked in.

## How to use

- Open a PDF using the system file picker. Navigate pages with the arrows.
- Select **Add text**, then tap the page to place a note. Undo removes the most recent note on that page. **Export copy** creates a new PDF via the system picker; the original is never overwritten by the app. Export is flattened to images, so selectable text, links, forms and accessibility information are not retained.
- In AI Studio, configure an endpoint and model. For Ollama use a reachable URL such as `http://10.0.2.2:11434` from an Android emulator (on a physical device use your computer's LAN address); enable Ollama's network access as needed. For API mode provide a base URL ending in `/v1`, such as `https://api.openai.com/v1`, a model and a key. The key is kept in memory only and must be re-entered after the process exits.
- Document context is sent only when **Include document text** is enabled and a message is sent. On older Android versions or image-only PDFs, paste text into the context field. Extraction is best-effort and limited to 12,000 characters. Models can propose two reader actions: go to a page or add a text note. Review and explicitly apply or dismiss each proposed action. Actions are validated against the current document; the model cannot export files or run arbitrary tools. Only the latest exchange is sent, not a conversation history.

## Privacy and limitations

PDFs are opened through the Android document picker and copied into private cache for rendering. AI requests go directly to the endpoint you configure; a local endpoint keeps requests on that network, while a cloud endpoint receives your message and any enabled context. Cleartext HTTP is enabled to support local Ollama; use HTTPS for remote services. Avoid exposing local servers on untrusted networks. Notes are temporary until exported and are lost when the app closes or another PDF is opened. Large PDFs may take time or memory to export. Password-protected PDFs are not supported.

## Build with GitHub Actions

The **Android APK** workflow builds a debug APK on every push and pull request, and can also be started manually from the Actions tab after the workflow exists on the default branch. Open a successful workflow run and download the **folio-debug-apk** artifact. Unzip it and install `app-debug.apk` on an Android device; you may need to allow installation from your file manager. This is a debug build, not a signed release for the Play Store. Artifacts expire after 14 days.
