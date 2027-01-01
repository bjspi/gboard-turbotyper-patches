<h1 align="center">⚡ Gboard Turbo-Type</h1>

<p align="center">
  <b>Your Gboard, now an AI voice keyboard.</b><br>
  Talk, and the text is there. Rewrite it with one tap.
</p>

<p align="center">
  <a href="https://morphe.software/add-source?github=bjspi/gboard-turbotyper-patches&name=Gboard%20Turbo-Type"><img alt="Add to Morphe" src="https://img.shields.io/badge/Morphe-Add%20Source-00A8FF?style=for-the-badge"></a>
  <img alt="Version" src="https://img.shields.io/badge/version-5.1.0.12-success?style=for-the-badge">
  <img alt="Gboard" src="https://img.shields.io/badge/Gboard-18.8.3-4285F4?style=for-the-badge">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-lightgrey?style=for-the-badge">
</p>

---

Turbo-Type is a set of patches for **Gboard 18.8.3**, applied with [Morphe](https://morphe.software). It is built on the excellent Gboard patches by **Jason Wu** ([jasonwu1994/Gboard-patches](https://github.com/jasonwu1994/Gboard-patches), "Gboard WU" v5.1.0) and keeps every one of them, then adds a complete layer for **fast dictation, LLM rewriting and smart replies**.

## ✨ Highlights

### 🎙️ Dictation that keeps up with you
- Tap the mic in Gboard's header and speak; the transcript lands **directly in the text field**, typically within a few hundred milliseconds of stopping.
- A compact recording bar with your prompts, a timer and an animation that follows your voice: a **trail of light** around the frame or a live **waveform** behind the prompts (or none). Hold the mic to discard without uploading anything. Misspoke? Tap the circular arrow or hold the timer to **start over at once** with the same prompt.
- **Custom vocabulary** and per-language transcription prompts for names, brands and jargon.

### ⚡ Pick your engine
| Provider | Mode |
|---|---|
| **Groq Whisper** | Direct upload, or via your own backend with smart routing, or **both routes racing in parallel** (fastest wins). Add several API keys and they **rotate automatically**. |
| **OpenAI** | GPT transcription as file, realtime or live stream |
| **Google Gemini** | Transcribe Live over WebSocket, or file based |
| **fal.ai** | Whisper / Wizper Large v3 |
| **Fireworks** | Whisper |

Connections are pre-warmed while you speak, so the request is ready the moment you stop.

On HTTP 429, Turbo-Type shows **Switching Groq key…**. Under Network, choose one, two (default), three or all available replacements. Direct uploads and backend requests share this limit. Groq rewriting can use a separate key list. Dictation, rewriting and the provider test skip each affected key for the server's `Retry-After` period, or 60 seconds if unspecified. Network shows how many keys are available and when the next one becomes available. Restarting Gboard resets these timers. Keys in the same organization may share a quota.

### 🪄 Rewrite with LLMs
- Your own prompts as **one-tap buttons**: during recording, on selected text, or dragged into **Gboard's toolbar** as tools with a text or **full-color emoji** label.
- **Instant Prompting:** say a trigger word plus an instruction ("Instruction: make this a polite English email") and get the finished text.
- Works with Groq, OpenAI, Gemini or **any OpenAI-compatible API** you add yourself (name, icon, URL, key, model list), including reasoning-effort control for supported models.
- Prompts can also be **edited from a computer over ADB**, see below.

With OpenAI selected, open the model picker for rephrasing or replies and tap **Benchmark**.
Choose models, a test prompt and a screenshot. Check the number of paid requests before you start.
Each model receives the same prompt once without the image and once with it. The timer includes
upload and generation of the full response. Image preparation is timed separately. For a more
stable comparison, select three rounds to rotate the order and see median times. The benchmark
leaves your active model and the original screenshot unchanged.

### 💬 Reply on screen
Use **R** to reply to a screenshot, clipboard text or collected voice notes. Under **Turbo-Type → Reply to context**, add your own reply templates. Tap a template to combine it with your spoken instructions, or hold it to send the template alone. Enable **Send now with dictation** for individual templates or rewording prompts. Tapping a button marked ↗ stops recording and sends your dictation so far to the AI.

- Enable **Preselect recent screenshots** and grant photo access to include screenshots from the last 90 seconds. You can change the time window. Collected voice notes take priority.
- Tap the image count to review the selection while recording. Hold a thumbnail to select just that image. With screenshots selected, your vision model receives them in chronological order.
- R opens a **panel in the keyboard area** with your sources, templates and a line that shows what the AI gets in addition to your instruction. The pencil opens the same panel for rewording selected text. Both can be switched back to the narrow bar in the settings.
- **Memory** keeps up to 60 recent messages per chat on your device and adds the matching chat to your next reply. Let Turbo-Type match the chat from a screenshot, or choose it yourself. View, edit or delete chats under **Reply to context**. Only the chosen chat is sent to your AI provider. Chats are not part of settings backups.
- **Regenerate** asks for more response options and keeps the earlier ones selectable.
- **Adjust** the options by voice or text, for example "take the second one, but shorter". The context stays the same, so no new screenshots are needed. Repeat it as often as you like.
- Adjust local JPEG compression and maximum edge length. The defaults are quality 83 and 2,048 pixels. On Android 11 and later, the picker also lets you request deletion of selected originals after the reply is inserted. If you discard the reply, you are asked first. On Android 12 and later, **Manage media** can skip the confirmation. This optional permission also lets Gboard edit and delete other accessible media without asking.
- Set **Response options** to 1–5 for each template or rewording prompt. If the model returns multiple distinct answers, tap one to insert it or cancel and choose later from pending jobs. A single answer goes straight into the text field. In the reply panel, tap **×1** next to the gear to choose the number for this reply, also without a template.

### 🧰 Everyday tools
- Under **Behavior**, enable **Use plain hyphens only** to request plain hyphens from the AI and replace typographic dashes with `-` locally before insertion. Paste and Undo preserve the original text.
- Select all, copy, cut and paste as toolbar tools. Choose **3 to 8 items** on Gboard's top toolbar.
- Under **Behavior**, put one or two shortcuts to the left of word suggestions. Choose **Paste**, **Clipboard** or **Select all** in either order, or turn the shortcuts off.
- Under **Transcription**, set how long **Undo** stays visible after dictation. Fractional seconds such as 1.3 are supported.
- Under Appearance and icons, preview four designs each for Paste, Clipboard and Select all, or switch to the original Gboard microphone. Your Paste icon applies to the toolbar and the suggestion strip.
- **Tools as grid** is enabled by default. It shows four icons per row without labels in a vertically scrolling grid. Turn it off under Appearance and icons to restore the original pages. Use Gboard's pencil button to drag tools into the order you want.
- **Emoji row** under Appearance and icons extends Gboard's emoji fast-access row to 20 to 60 emojis (default 30) that scroll freely. Choose the spacing, sort by your most used emojis of the last six months and hide the remove button. Turn it off to restore the original row.
- The automatic Undo prompt after deleting text is hidden by default. Turn it back on under Behavior. Manual Undo remains available.
- **Search** all Turbo-Type settings from one field; switches and dialogs work right in the results.
- Turbo-Type follows the system language: German on German devices, English everywhere else.
- Saved recordings can be retried or discarded; haptic feedback, diagnostics and log export.

## 🚀 Install

1. Install [Morphe](https://morphe.software) on Android.
2. Add this source: **[tap here](https://morphe.software/add-source?github=bjspi/gboard-turbotyper-patches&name=Gboard%20Turbo-Type)**, or paste `github.com/bjspi/gboard-turbotyper-patches` as a patch source.
3. Patch the original **Gboard 18.8.3.1022711984-release-arm64-v8a** (176125038) and pick the patches you want.
4. Open Gboard settings → **Turbo Type Patches** and enter your API key(s). The menu entry and the settings header show the installed patch version.

Morphe checks `patches-bundle.json` on `main` and offers an update whenever a new version is published. `patches-gboard.mpp` always holds the newest build.

### Update an existing installation

Refresh the patch source in the same Morphe Manager installation. Re-patch the original Gboard 18.8.3 ARM64 package with the same package name and signing key. If installation starts automatically, let it finish. Otherwise tap **Install** once. Check the build number in **Gboard settings → Turbo-Type → Diagnostics**.

If Android reports `INSTALL_FAILED_DUPLICATE_PACKAGE` while two installations are pending, wait for the first one to finish and check the build number before retrying. This error alone does not require uninstalling Gboard. Keep your Morphe signing key backed up for future updates.

## 🔧 Edit prompts over ADB

Read and change the rewording prompts from a computer instead of typing on the phone. Only the ADB shell has access. The built-in help lists every command with your installation's address filled in:

```bash
adb shell content read --uri content://com.google.android.inputmethod.latin.turbotype_connections/help
```

If you renamed the package while patching, find the address first:

```bash
adb shell "dumpsys package providers | grep -o '[A-Za-z0-9._]*turbotype_connections' | sort -u"
```

The most common commands (`B` = `content://com.google.android.inputmethod.latin.turbotype_connections`):

| Task | Command |
|---|---|
| Back up / view all prompts (JSON list in button order) | `adb shell content read --uri B/prompts > prompts.json` |
| Replace one prompt's instruction (name and icon stay) | `adb shell content write --uri B/prompts/<id or name> < instruction.txt` |
| Change single fields, e.g. `{"name": "New"}` | `adb shell content write --uri B/prompts/<id or name> < change.json` |
| Replace all prompts | `adb shell content write --uri B/prompts < prompts.json` |
| Delete one prompt | `adb shell content delete --uri B/prompts/<id or name>` |
| Check the last write (`ok …` or `error …`) | `adb shell content read --uri B/prompts_status` |

For reply templates, use `B/reply_templates` in place of `B/prompts`. Both lists support partial updates such as `{"sendOnTap":true,"variants":3}` on an individual entry. Both use `B/prompts_status` to report the result. Check it after writing because `adb` can exit with 0 even on errors.

## Back up Turbo-Type and Gboard WU patch settings over ADB

The same ADB shell can export and import the JSON file used by the Turbo-Type settings screen. It includes both Turbo-Type and Gboard WU patch settings. Older Turbo-Type backups still work and leave WU settings unchanged. Keep backups private, as they include personal prompts and vocabulary.

```bash
B=content://com.google.android.inputmethod.latin.turbotype_connections
adb shell content read --uri "$B/settings" > Gboard-WU-Turbo-Type.json
adb shell content write --uri "$B/settings" < Gboard-WU-Turbo-Type.json
adb shell content read --uri "$B/settings_status"
```

By default, the export omits API keys, tokens, the FTP password and the Web Clipboard pairing code. Use `/settings_with_keys` for an explicit **plaintext** export including credentials. Import either file through `/settings` (UTF-8, up to 4 MiB). Omitted settings keep their current values. If the status says `pending`, check it again until it says `ok` or `error`.

## 🔐 Privacy

Bring your own API keys. Audio and text go only to the providers you configure; nothing is sent anywhere otherwise. Keys are stored on your device.

## 📄 License & credits

GPL-3.0, like the upstream project. Huge thanks to [Jason Wu](https://github.com/jasonwu1994/Gboard-patches) for the foundation.
Morphe is referenced for compatibility only. This project is not affiliated with Morphe or Google.
