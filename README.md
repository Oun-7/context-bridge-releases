# Context Bridge

Carry a conversation from ChatGPT, Claude, or Gemini into a new chat. Open the extension on the conversation you want to keep, choose how much context to carry forward, and paste the handoff into your next chat.

**Chrome 120 or later · Version 0.2.2**  
[Download Context Bridge for Chrome (.zip)](https://github.com/Oun-7/context-bridge-releases/releases/download/v0.2.2/context-bridge-0.2.2.zip)

**AI Summary is under construction and is not currently usable.** Use **Raw** or **Optimized** to create a handoff in version 0.2.2. Both work locally without an API key.

In v0.2.2, Settings validates the custom endpoint as a URL and announces API permission changes to screen readers.

## Install in Chrome

1. Download **context-bridge-0.2.2.zip** using the link above or the named asset on the release page.
2. Extract the entire ZIP into a permanent folder, such as `Documents/Context Bridge`. Open the folder and locate `manifest.json` at its top level.
3. In Chrome, open `chrome://extensions` and turn on **Developer mode**.
4. Click **Load unpacked** and select the extracted folder containing `manifest.json`. Chrome will show a **Context Bridge** card. Keep that folder in place while the extension is installed.
5. Open Chrome’s **Extensions** menu and pin **Context Bridge** for easy access.

The ZIP contains the manifest, popup and settings pages, background worker, capture script, shared JavaScript, stylesheet, and icons. Keep all files and subfolders together.

## Make your first handoff

1. Open a conversation on ChatGPT, Claude, or Gemini and wait for the current response to finish. Load any earlier messages you want to carry.
2. Click the **Context Bridge** toolbar icon. Review the preview and the capture coverage details. Use **Refresh** after loading more messages.
3. Choose **Raw** for a full transcript of the loaded turns or **Optimized** for a shorter local export. Click **Copy context**.
4. Open a new chat, paste the handoff, and tell the assistant what you want to do next.

## Implemented and working

| Feature | What you can do in 0.2.2 |
| --- | --- |
| Conversation capture | Capture the loaded branch on ChatGPT, Claude, or Gemini. The handoff keeps speaker order and visible code. Earlier unloaded messages, attachment contents, and alternate branches are outside the capture. |
| Raw and Optimized | Export locally without an API key. Optimized removes extra whitespace outside code. In Settings, you can also choose to shorten long code blocks with an omission marker. |
| Preview and copy | Review the handoff, character count, and estimated token count. Copy it as plain text or use the selected preview if clipboard access fails. |
| Local data controls | Keep up to five recent captures within a 4 MB budget. Captures older than 24 hours are removed at the next cleanup. **Clear captures and summaries** removes saved handoffs. Settings also lets you remove the saved API key. |

If you previously saved an API key, it is stored locally in your browser profile without encryption. You can remove it in Settings.

## Future updates

- **AI Summary.** Generate a shorter handoff that preserves decisions and open questions. The Summary tab and provider settings are visible while development continues.
- **Files in context.** Identify photos, code files, and other attachments from either speaker in the turn where they appeared. A file checklist will help users match the original files when supplying them to the new chat.
- **More assistants and browsers.** Priority assistants are Grok, Manus, Meta AI, and Perplexity. Firefox, Brave, and Opera are planned browser launches.
- **More control over exports.** Download a Markdown handoff, choose individual turns, or export messages added since the last handoff.
- **Clearer next steps.** Add a “Resume from here” note and trace decisions or open questions in a summary back to the supporting turns.
- **Reliability.** Add shared capture tests across assistants, improve feedback for temporary Gemini outages, and investigate slow summaries when the popup closes.

Context Bridge is independent of the supported AI providers.
