# Changelog

# 5.1.0.12 (2027-01-01)

Adjust reply options by voice or text

### Changes

* **Gboard:** Say or type what should change about the suggested replies, without new screenshots
* **Gboard:** Choose 1 to 5 replies right in the reply panel, also without a template
* **Gboard:** Rewording prompts use the whole text when nothing is selected
* **Gboard:** Discarding a reply can also delete its screenshots, after asking you
* **Gboard:** Cancelling a request for more replies keeps the earlier ones
* **Gboard:** Notices close by themselves, and screenshots are prepared while you speak

# 5.1.0.11 (2027-01-01)

A better emoji row, Reply memory and a keyboard panel

### Changes

* **Gboard:** Emoji row: show 20 to 60 emojis instead of 10, closer together and with free scrolling. Your most used emojis of the last six months come first, and the remove button is hidden. Adjust or turn it off under Appearance and icons.
* **Gboard:** Reply memory: keep recent messages per chat on your device and use them for the next reply. Match the chat from a screenshot or choose it yourself. View, edit and delete chats in the settings.
* **Gboard:** R opens a panel in the keyboard area with clipboard, screenshots, memory, voice notes and your templates. It always shows what the AI gets in addition to your instruction.
* **Gboard:** The pencil opens the same panel for rewording selected text. Both panels can be switched back to the narrow bar.
* **Gboard:** Regenerate replies to get more options while the earlier ones stay selectable.
* **Gboard:** Direct screen capture for replies is now off by default. Turn it on under Reply to context.

# 5.1.0.10 (2026-12-29)

Reply templates, recent screenshots and model benchmarks

### Changes

* **Gboard:** Review recent screenshots while recording and send selected images in chronological order. Set the time window, JPEGli quality and maximum image size.
* **Gboard:** Optionally delete selected originals after inserting a reply. Android can skip confirmation with Manage media access.
* **Gboard:** Create reply templates and edit them over ADB. Tap a prompt to send the dictation so far, or hold a reply template to use it without speech.
* **Gboard:** Request up to five response options per prompt and choose one before insertion. Reopen saved options without another API request.
* **Gboard:** Compare OpenAI models with the same prompt with and without a screenshot. Added GPT-6.1 Terra, GPT-6.2 Sol and Astra, and GPT-6.3 Astra to both model pickers.
* **Gboard:** Choose one or two shortcuts beside suggestions, adjust Undo duration in fractional seconds and optionally replace typographic dashes with plain hyphens.

# 5.1.0.9 (2026-12-26)

Faster voice note sharing, with labels

### Changes

* **Gboard:** Sharing a voice note now takes one tap: Transcribe handles only this note, Collect saves it for later
* **Gboard:** Fixed: a note you only transcribed no longer ends up in the collection
* **Gboard:** Collect from the transcript as well: tap Collect too after reading a note
* **Gboard:** Optional labels when collecting, such as who sent the note or its topic; they appear under Transcribe all and give R more context
* **Gboard:** Clearer icons in the share menu, and better contrast on buttons in dark mode

# 5.1.0.8 (2026-12-25)

A live waveform behind your prompts

### Changes

* **Gboard:** New recording animation: a soft, connected waveform of your voice flows from the microphone to the left behind the prompts
* **Gboard:** Choose between none, moving light and waveform under Turbo-Type, Behavior, Recording animation; your earlier moving light setting is kept
* **Gboard:** Prompt buttons turn slightly translucent while the waveform is shown, so names and timer stay readable

# 5.1.0.7 (2026-12-24)

Start a recording over with one tap

### Changes

* **Gboard:** New circular arrow button at the right end of the prompts drops the current recording and starts a new one at once, keeping the chosen prompt, reply source and language
* **Gboard:** Holding the timer now also starts over; holding the microphone still discards without uploading
* **Gboard:** The light around the recording bar follows the voice more closely
* **Gboard:** Diagnostics name the app that keeps Gboard waiting when the keyboard freezes

# 5.1.0.6 (2026-12-24)

A recording bar that reacts to your voice

### Changes

* **Gboard:** The light around the recording bar is now a soft trail that grows brighter and longer while you speak and glows gently in pauses
* **Gboard:** Recording microphone, light and selected prompt share one green color, and the other prompts lose their outline while recording
* **Gboard:** The recording timer no longer shifts while counting
* **Gboard:** The Undo bar after inserting a dictation gives way to the toolbar after 2 instead of 4 seconds

# 5.1.0.5 (2026-12-22)

Installs on Android 12 again

### Changes

* **Gboard:** Lower the minimum Android version to 12 (API 31) when the original Gboard download requires 12L, so the patched app can be installed
* **Gboard:** No changes on newer Android versions

# 5.1.0.4 (2026-12-22)

Maintenance release

### Changes

* **Gboard:** No functional changes since 5.1.0.3
* **Gboard:** Skip two LAN FTP test classes that fail when their random port is taken

# 5.1.0.3 (2026-12-22)

Ready sooner for very short dictations

### Changes

* **Gboard:** Opening the keyboard prepares the transcription connection again, so very short dictations do not wait for it
* **Gboard:** This takes a single request, and only when the connection has been idle for about three minutes

# 5.1.0.2 (2026-12-22)

Settings search, German and English interface, and connections only when needed

### Changes

* **Gboard:** Search all Turbo-Type settings from one field; switches and dialogs work right in the results
* **Gboard:** The interface follows the system language: German on German devices, English everywhere else
* **Gboard:** Servers are contacted when a recording starts, no longer each time the keyboard opens
* **Gboard:** The rewriting provider is pre-warmed only when a prompt is chosen or the menu opens with selected text
* **Gboard:** Consecutive dictations are separated by a space
* **Gboard:** Silence shows a clear message instead of being retried as a connection error
* **Gboard:** Live dictation continues when the same text field restarts its input connection
* **Gboard:** Transcribing a single shared voice note no longer mixes up files
* **Gboard:** Undo stays visible for four seconds after inserting, then the Gboard toolbar returns
* **Gboard:** The last reply screenshot is deleted after about an hour

# 5.1.0.1 (2026-12-18)

Gboard 18.8.3, a compact tool grid and automatic Groq key rotation

### Changes

* **Gboard:** Update to Jason Wu 5.1.0 and port Turbo-Type to Gboard 18.8.3.1022711984-release-arm64-v8a (176125038). Use this original Gboard build when patching.
* **Gboard:** Bring in WU features including Snippets & Scripts, the second toolbar, custom themes, Frosted Glass and language model settings.
* **Gboard:** Show a vertically scrolling grid with four unlabeled icons per row by default. Use the pencil to reorder tools or turn off the grid to restore the original pages.
* **Gboard:** Retry Groq requests on HTTP 429 with the next available key. Choose one, two (default), three or all available replacements.
* **Gboard:** Share Groq cooldowns across dictation, audio files, rewriting and provider tests. Honor Retry-After or wait 60 seconds when it is missing. Network settings show availability and the next unlock time.

# 3.11.136 (2026-12-18)

Custom toolbar icons, larger prompt editors and combined settings backups

### Changes

* **Gboard:** Choose from four icon designs each for Paste, Clipboard and Select all, with previews in settings. The Paste icon also appears beside word suggestions.
* **Gboard:** Hide the automatic Undo prompt after deleting text by default. You can turn it back on under Behavior or use manual Undo at any time.
* **Gboard:** Give prompts and other multiline editors nearly the full screen height, keep their buttons accessible and restore your scroll position when you go back.
* **Gboard:** Back up and restore Turbo-Type and Gboard WU patch settings together in the app or over ADB. Credentials are excluded by default. Use /help for commands and /settings_with_keys for explicit plaintext exports.
* **Gboard:** Show the installed patch version in both settings menus and identify the combined bundle as GBoardWuTT.
* **Gboard:** Keep local development builds separate from official releases and verify the release version before publishing.

# 3.11.134 (2026-12-18)

Paste beside word suggestions

### Changes

* **Gboard:** Show the toolbar Paste button to the left of word suggestions, including when revisiting a word.
* **Gboard:** Let Gboard fit its suggestions into the remaining width. Turn the button off under Turbo-Type → Appearance to restore the full width.
* **Gboard:** Finish active word composition before pasting text so the word around the cursor is preserved.

# 3.11.133 (2026-12-13)

Parallel Groq warm-up, faster upload checks and reliable cancellation

### Changes

* **Gboard:** Warm both Groq connections, the backend and the rewording provider in parallel. Repeated triggers share pending probes, so a slow server no longer delays the others or blocks network changes.
* **Gboard:** Cancel stale probes when switching networks and reset the backend upload speed and latency estimates. Keep custom ports when warming rewording providers.
* **Gboard:** Verify the recording and each uploaded chunk, calculate the full SHA-256 and collect the remaining audio in one sequential pass. Reject changed bytes before sending the final request.
* **Gboard:** Stop sending duplicate cleanup requests after cancellation. Skip status checks for cancelled uploads and release temporary backend audio after a terminal transcription failure.
* **Gboard:** Replace a sleeping deadline thread per recording with a shared timer and wake idle uploads when data arrives.
* **Gboard:** Enforce the configured HTTP timeout across the whole request. Auto-retry now handles socket and call timeouts, while keyboard dismissal cancels the retry delay immediately.
* **Gboard:** Isolate Groq races and delayed backup requests in one coordinator. Cancellation wakes waiting requests without polling, and late responses cannot replace a winner or revive an expired race.
* **Gboard:** Write route timings in the background so file I/O does not delay text insertion. Exports wait for queued rows.
* **Gboard:** Add regression tests for upload integrity, cleanup, deadlines, cancellation, separate connections, retries and route exports.
* **Gboard:** Document in-place Morphe updates and how to handle duplicate pending installations.

# 3.11.132 (2026-12-12)

Faster path from Stop to transcript, Groq review fixes

### Changes

* **Gboard:** Stop to transcript: the WAV header is written in one call and no longer flushed to flash (fsync) before the upload starts
* **Gboard:** AAC/Opus recordings end as soon as Stop is tapped instead of after the next 50 ms poll
* **Gboard:** The HTTP timing log (Diagnose → connections) is written in the background, no longer on the request thread before the transcript is returned; the export still contains every row
* **Gboard:** Key presses no longer ask Android's package manager whether Turbo-Type is installed; the answer is read once per process
* **Gboard:** Settings are read with typed lookups instead of copying all settings on every read (several per key press and per dictation); values of an unexpected type still fall back to the default
* **Gboard:** Auto-retry now also repeats a request timeout (HTTP 408) and, with several Groq keys, a rate limit (HTTP 429), using the next key; other 4xx errors still fail at once
* **Gboard:** Removed the unused Rambler-based Groq runtime and its retry bar (no patch called them since Turbo-Type replaced them)
* **Gboard:** Code cleanup: shared Whisper form fields and file streaming in one place, one helper for the Gemini fallback of the rewording provider
* **Gboard:** New tests for typed settings reads, the retry rules and the WAV header

# 3.11.131 (2026-12-01)

Choose the language of shared voice notes

### Changes

* **Gboard:** Share menu and transcription overlay: new language row (Auto / DE / EN) for shared voice notes
* **Gboard:** DE and EN send the language and the matching German or English transcription prompt; Auto sends neither
* **Gboard:** The last chosen language is remembered and preselected next time (also used by "Collect")
* **Gboard:** Switching the language in the overlay transcribes the notes again; transcripts are cached per language, so switching back is instant
* **Gboard:** R uses each note's transcript in the language last chosen for it

# 3.11.130 (2026-11-22)

Hold the idle mic to dictate in English

### Changes

* **Gboard:** Long-press the Turbo-Type mic while idle to start a recording that is always transcribed in English, with the English transcription prompt.
* **Gboard:** Switch Gboard's visible layout to an enabled English language for the recording and switch back after sending, discarding or closing the keyboard; no switch when English is already active, and a language the user picks meanwhile is kept.
* **Gboard:** Show "EN" in the recording timer and an English start status.
* **Gboard:** A hold that just discarded a recording does not start a new one.

# 3.11.129 (2026-11-19)

Apply Gboard language changes to the current recording

### Changes

* **Gboard:** Resolve the active Gboard language and its transcription prompt when recording stops, including the Groq backend route.
* **Gboard:** Use post-recording file transcription when a Live provider follows the Gboard language.
* **Gboard:** Log the final language with the recording session ID.
* **Gboard:** Keep only the current patch bundle in local build outputs.

# 3.11.128 (2026-10-30)

Built-in ADB help for prompts

### Changes

* **Gboard:** "adb shell content read --uri …turbotype_connections/help" lists every command for reading and editing prompts over ADB. The address of the installation is already filled in, also for a renamed package.
* **Gboard:** The public README now explains editing prompts over ADB and mentions custom OpenAI-compatible rewording providers.

# 3.11.127 (2026-10-30)

Edit rewording prompts over ADB

### Changes

* **Gboard:** The rewording prompt buttons can be read and changed from a computer over ADB, without typing on the phone. Only the ADB shell has access.
* **Gboard:** All prompts at once: "content read/write" on …/prompts as a JSON list in button order. Entries without an id become new prompts.
* **Gboard:** Single prompts by id or name: read, replace the instruction with plain text or change name/text with a JSON object, create new ones, delete them.
* **Gboard:** Every write is checked completely first; a broken file changes nothing. …/prompts_status shows the result of the last write.

# 3.11.126 (2026-10-30)

Custom rewording providers

### Changes

* **Gboard:** Rewording can now use any OpenAI-compatible API: Umformulieren → Anbieter → "Eigenen Anbieter hinzufügen …". Each provider has a name, an icon (emoji or short text), an HTTPS base URL, an API key and a comma-separated model list; several providers can be saved and switched like Groq, OpenAI and Gemini.
* **Gboard:** The model is chosen from the provider's list or entered as a custom ID. "Modelle vom Server laden" fills the list from GET …/models and checks the URL and key at the same time.
* **Gboard:** Denkaufwand applies to custom providers: Niedrig/Mittel/Hoch are sent as reasoning_effort, "Keiner" and "Modell-Standard" send nothing.
* **Gboard:** Custom provider keys stay out of settings exports without keys. Deleting a provider removes its key and switches rewording back to Groq.

# 3.11.125 (2026-10-22)

IP version setting moved to Netzwerk

### Changes

* **Gboard:** "IP-Version für Verbindungen" now sits in its own Netzwerk section on the Turbo-Type main page instead of under Transkription. It always applied to every Turbo-Type connection: transcription, rephrasing, backend, live providers and warm-up.

# 3.11.124 (2026-10-22)

Choose the IP version for connections

### Changes

* **Gboard:** New setting under Transkription → Verhalten: "IP-Version für Verbindungen" with IPv4 zuerst (default), IPv6 zuerst, Nur IPv4 and Nur IPv6. If a "Nur" choice leaves no address for a server, all addresses are used instead of failing.
* **Gboard:** Changes appear in the diagnostics trace as ip_preference.

# 3.11.123 (2026-10-22)

Fast connects on Wi-Fi with broken IPv6

### Changes

* **Gboard:** Connections to Groq and OpenAI now try IPv4 first. On a Wi-Fi whose IPv6 route is dead, every connect first waited out the IPv6 timeout, so a transcription took about 12 s instead of 0.3 s although the Wi-Fi itself was fast. IPv6 stays the fallback.
* **Gboard:** The diagnostics trace logs every connection attempt (connect_ok / connect_failed) with IPv4/IPv6 and its duration.

# 3.11.122 (2026-10-22)

No more endless hangs on a dead Wi-Fi

### Changes

* **Gboard:** DNS lookups now give up after 5 s. On a Wi-Fi that is still connected but dead, a lookup could block for many minutes: transcription stayed on "Transkribieren…" and the next dictations stuck at "Mikrofon startet…" until Gboard was restarted.
* **Gboard:** Direct/backend race and Groq hedge have a hard overall deadline, so a stuck request can no longer hold the dictation.
* **Gboard:** Closing the keyboard or leaving the field now cancels a running transcription at once; the recording stays under "Offene Vorgänge" for a retry.
* **Gboard:** New diagnostics: dns_timeout, legs_deadline and worker_queue_wait.

# 3.11.121 (2026-10-22)

Diagnostics export fix, main-thread watchdog

### Changes

* **Gboard:** "Diagnose exportieren" no longer crashes Gboard: the log (up to 20 MB) is streamed into the file instead of being kept in the activity state, which failed with TransactionTooLargeException and left an empty file.
* **Gboard:** New main-thread watchdog while the keyboard is in use: if Gboard's main thread hangs for 2 s or more, the trace logs the stalled stack (and later blocked and Turbo-Type threads) plus the recovery time. Android reports no ANR for a hanging keyboard, so these freezes were invisible before.
* **Gboard:** At start the trace records why the previous Gboard process ended (crash, ANR with main stack, low memory, restart button, update).
* **Gboard:** The full diagnostics trace can be read over ADB via the existing shell-only provider at /trace.

# 3.11.120 (2026-10-17)

Nur diese first, with a "1" icon

### Changes

* **Gboard:** In the Transkribieren choice, "Nur diese" now comes first, before "Mit Sammlung", and has a simple "1" icon.

# 3.11.119 (2026-10-17)

Replies keep the voice note collection

### Changes

* **Gboard:** A reply with R no longer removes the voice notes it used, so a reply that did not fit can simply be made again. The collection now only ends with Neue Sammlung or 15 minutes after the newest voice note.

# 3.11.118 (2026-10-17)

Transcribe only this voice note or with the collection

### Changes

* **Gboard:** When voice notes are collected, Transkribieren in the share menu asks: "Mit Sammlung" (e.g. 3 gesammelte + diese = 4 Sprachnachrichten) or "Nur diese", which reads only the shared note and leaves the collection unchanged.
* **Gboard:** Clearer text for Neue Sammlung: "Verwirft die 3 bisherigen und beginnt mit dieser neu".

# 3.11.117 (2026-10-17)

Transcript separators, list icon for Sammeln

### Changes

* **Gboard:** In the transcript overlay a "----------" line separates the transcripts of several voice notes.
* **Gboard:** "Sammeln" in the share menu has a list icon.

# 3.11.116 (2026-10-17)

One voice note collection, Neue Sammlung

### Changes

* **Gboard:** Voice notes go into one collection for both Transkribieren and R. Transkribieren shows the shared note together with everything collected and no longer clears the collection; R still removes the notes it used. The collection expires 15 minutes after the newest note.
* **Gboard:** The share menu is now Transkribieren (shows e.g. "3 gesammelt + diese = 4"), Sammeln and, when something is collected, Neue Sammlung, which drops the earlier notes and starts over with the shared one.
* **Gboard:** The Zusammenfassen button in the transcript overlay has its own row, so Kopieren no longer wraps.

# 3.11.115 (2026-10-17)

Share entry labeled with the app name

### Changes

* **Gboard:** The single share entry for voice notes is labeled with the app's own name (Gboard) again instead of "Turbo-Type".

# 3.11.114 (2026-10-17)

One share entry with a fixed-order menu

### Changes

* **Gboard:** Sharing a voice note now shows a single "Turbo-Type" entry. It opens a menu with Transkribieren, Für Transkription sammeln and Für Antwort sammeln, always in this order, each with an icon and the number of notes already collected.
* **Gboard:** New setting "Ein Eintrag im Teilen-Menü" (on by default). Off brings back the three separate share entries, which Android sorts by usage.

# 3.11.113 (2026-10-15)

One reply prompt, Antwort auf Kontext as its own menu

### Changes

* **Gboard:** Replies via R use a single system prompt for every context (voice notes, clipboard, screenshot); the context tags tell the model what it gets. Unedited earlier per-context prompts are dropped automatically.
* **Gboard:** "Antwort auf Kontext" is its own entry in the Turbo-Type main menu, right below Umformulieren: source, voice note collection, own context, reply prompt and model.

# 3.11.112 (2026-10-15)

Collect voice notes for one transcript, summary button

### Changes

* **Gboard:** Share sheet order: Transkribieren, Für Transkription sammeln, Für Antwort sammeln.
* **Gboard:** New share entry "Für Transkription sammeln": collects voice notes without a dialog and transcribes them in the background. The next "Transkribieren" shows all of them together, oldest first; closing the overlay ends that collection. It is separate from the collection for replies.
* **Gboard:** The transcript overlay has a "Zusammenfassen" button: the transcript is rewritten with your summary prompt by the rewording provider; "Original" switches back, Kopieren copies what is shown.
* **Gboard:** New setting "Prompt für Zusammenfassen" under Umformulieren > Sprachnachrichten transkribieren, with a default that lists the key points and everything that needs your reaction.

# 3.11.111 (2026-10-15)

Voice notes as reply context, transcribe shared voice notes

### Changes

* **Gboard:** Two new share sheet entries for voice notes (WhatsApp and other apps): "Für Antwort sammeln" collects without a dialog and transcribes each note right away in the background; "Transkribieren" shows a voice note as text in an overlay with Kopieren.
* **Gboard:** Toolbar R uses collected voice notes as context: the bar shows a voice chip next to clipboard and screenshot, preselected when notes are collected. After the reply is written exactly those notes are removed; a collection expires 15 minutes after the last shared note.
* **Gboard:** Own system prompt for replies to voice notes, editable under Antwort auf Kontext.
* **Gboard:** New setting "Eigener Kontext für Antworten": standing context (who you are, tone, address) sent with every reply via R.
* **Gboard:** Shorter source chips while recording a reply (🎙 n, 📋, 📷).
* **Gboard:** Shared mp3, webm and flac audio is accepted for transcription.

# 3.11.110 (2026-10-15)

Paste tool, reply recording starts at once, clipboard chip switch

### Changes

* **Gboard:** New toolbar tool "Einfügen" (clipboard with a down arrow): pastes the current clipboard at the cursor, also in password fields. Drag it into the toolbar like Copy and Cut.
* **Gboard:** New switch in Turbo-Type > Darstellung for the clipboard chip in the suggestion bar (recently copied text or image). It is Gboard's own setting from Gboard > Clipboard, so both always match and it applies at once.
* **Gboard:** Toolbar R is now called "Antwort auf Kontext".
* **Gboard:** R starts recording at once when text was copied. While recording, the bar shows Zwischenablage (preselected) and Screenshot next to the timer; Screenshot asks for the screen capture and then records again, switching back to the clipboard keeps the recording. The "Antwort-Hinweis" label is gone.
* **Gboard:** Whisper temperature is set with a slider (0 to 1 in steps of 0.05) plus "Nicht senden"; values chosen before stay valid.

# 3.11.109 (2026-10-15)

Transcription prompts and Whisper temperature

### Changes

* **Gboard:** New default transcription prompts for German and English, the same instruction prompts as the WhisperTyper desktop app. In a Groq Whisper benchmark they kept punctuation and capitalization without the dropped or rewritten passages the short sample-sentence prompts sometimes caused. Prompts you never edited are updated; your own prompts stay as they are.
* **Gboard:** New "Whisper-Temperatur" setting below the Whisper model for Groq and Groq via backend: 0 (default, the same recording always gives the same text), 0.1 to 1, or not sent at all. Previously no temperature was sent.

# 3.11.108 (2026-10-09)

Robust colored emoji toolbar icons

### Changes

* **Gboard:** Emoji prompt tools in Gboard's toolbar are recognized in three independent ways: the bitmap itself (now kept alive), an invisible marker in the bitmap, or the key's description matching the prompt label. Any one is enough to show the emoji in its own colors.
* **Gboard:** A guard re-applies the colored icon if Gboard swaps the key icon later, for example after a theme or state change.
* **Gboard:** Diagnostics log how each toolbar key icon was matched.
