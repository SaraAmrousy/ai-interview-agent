# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the app

This is a zero-build project. There is no npm install, no bundler, and no compilation step.

**Start the dev server:**
```bash
npx serve -p 3456 .
```
Then open `http://localhost:3456` in a browser.

The server config is also in `.claude/launch.json` under the name `iyan-interview`, so the Claude Code preview panel can start it automatically.

> ⚠️ Do NOT open `index.html` directly via `file://` — `config.js` is loaded via `<script src="config.js">` and works fine over HTTP, but `fetch()` calls fail on the `file://` protocol.

## Configuration

API key and model are set in `config.js` (never `config.json`):

```js
window.IYAN_CONFIG = {
  api_key: "YOUR_GEMINI_KEY",
  model:   "gemini-2.5-flash"   // or gemini-2.0-flash, gemini-2.0-flash-lite
};
```

`index.html` reads this on `DOMContentLoaded` via `window.IYAN_CONFIG`. The model can also be overridden at runtime from the Setup screen dropdown.

## Architecture

Everything lives in two files:

| File | Purpose |
|------|---------|
| `index.html` | Single-file SPA — all HTML, CSS, and JS |
| `config.js` | Runtime config injected as `window.IYAN_CONFIG` |

### Three-screen SPA flow

```
Screen 1 (Setup) → Screen 2 (Chat) → Screen 3 (Report)
     #screen-setup      #screen-chat      #screen-report
```

`showScreen(id)` toggles the `.active` class. Navigation is one-way except "New Interview" which resets state and returns to Setup.

### Global state object `S`

All runtime state lives in a single object declared near the top of the `<script>` block:

```js
const S = {
  apiKey, model, projectName, goal, audience, numQ, customQ,
  lang,              // 'ar' | 'en' — set by pickLang()
  conversation,      // Gemini message history [{role, parts}]
  userMsgCount,      // excludes the name-question turn (used for progress bar)
  langMismatchCount, // consecutive messages in the wrong language
  isThinking, isRecording, recognition,
  reportData, interviewDate,
  lastAttemptMessages, lastAttemptOptions,  // for retry logic
}
```

### Key functions

| Function | What it does |
|----------|-------------|
| `startInterview()` | Validates form, resets `S`, navigates to Chat screen |
| `pickLang(lang)` | User picks Arabic/English; sets `S.lang`, sends hidden kickoff message, calls `fetchAI()` |
| `buildSysPrompt()` | Builds the Gemini system prompt — language rule is the FIRST line (critical for enforcement) |
| `fetchAI(opts)` | Main AI call — detects `[DONE]` marker in response to trigger session lock |
| `sendMessage()` | Reads input, calls `checkLangMismatch()`, pushes to `S.conversation`, calls `fetchAI()` |
| `callGemini()` | Raw Gemini API call via `fetch()` to `v1beta/models/{model}:generateContent` |
| `callWithRetry()` | Wraps `callGemini` with exponential backoff (2 s, 4 s) |
| `showReportPrompt()` | Called when `[DONE]` is detected — disables input, shows report card |
| `endInterview()` | Navigates to Report screen, calls `generateReport()` |
| `generateReport()` | Calls Gemini with `maxTokens:1000, temperature:0.1`, uses 3-tier JSON parsing fallback |
| `renderReport(d)` | Populates all report sections from parsed JSON — uses `d.sentiment_label` (not `d.sentiment`) |
| `checkLangMismatch(text)` | Detects if user is writing in a different language; triggers switch card after 2 consecutive mismatches |

### AI session / conversation management

- **History trimming:** When `S.conversation` exceeds 22 entries, it is trimmed to `[first, ...last 20]` — preserving the kickoff context message.
- **[DONE] marker:** The system prompt instructs the AI to append `[DONE]` on the closing message. `fetchAI()` strips it before display and calls `showReportPrompt()`.
- **Language enforcement:** `buildSysPrompt()` places the language rule (`🔴 CRITICAL — LANGUAGE RULE`) as the very first content, and the kickoff message in `pickLang()` also embeds a language reminder.
- **Language switch:** If `checkLangMismatch()` fires twice consecutively, `showLangSwitchPrompt()` renders an inline card. `confirmLangSwitch()` updates `S.lang`, injects a silent system exchange into `S.conversation`, and rebuilds the prompt on the next call.

### Report JSON contract

`generateReport()` expects Gemini to return a JSON object with these fields:

```json
{
  "sentiment":        "وصف نصي",
  "sentiment_label":  "positive" | "neutral" | "negative",
  "sentiment_reason": "...",
  "themes":           ["...", "..."],
  "quotes":           ["...", "..."],
  "insights":         ["...", "..."],
  "summary":          "..."
}
```

`renderReport()` maps `sentiment_label` → CSS class (`s-positive`, `s-neutral`, `s-negative`). The 3-tier JSON fallback: (1) direct `JSON.parse`, (2) smart-quote normalisation + regex fence strip, (3) per-field regex extraction.

### Theming & font size

- Dark/light toggle: `toggleTheme()` sets `data-theme="light"` on `<html>` and persists to `localStorage`.
- Font scaling: `setFS(size)` adds `fs-large` or `fs-xl` class to `<html>`.
- Both are restored on load by an IIFE (`restorePrefs`).

### Voice input

`toggleVoice()` uses the Web Speech API with `continuous: true`. Language is set from `S.lang` (`ar-SA` or `en-US`). `confirmLangSwitch()` also updates `S.recognition.lang` live if recording is in progress.

### PDF export

`exportPDF()` uses `jsPDF` (loaded from CDN). It writes both the structured report and the full transcript into an A4 PDF. The library is checked with `if (!window.jspdf)` before use.
