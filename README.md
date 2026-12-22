<div align="center">

# UwU Kahoot AI

### A local-first AI companion for live Kahoot and Blooket questions

![Chrome extension](https://img.shields.io/badge/Chrome-Manifest%20V3-4f46e5?style=for-the-badge&logo=googlechrome&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20AI%20Studio-Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-Multi--model-7c3aed?style=for-the-badge)
![RAUL-1.0](https://img.shields.io/badge/License-RAUL--1.0-14b8a6?style=for-the-badge)

**Bring your own API keys · Multiple provider keys · Local AI-answer history · No hosted AI backend**

</div>

---

## What it does

UwU Kahoot AI sends question data from the selected Kahoot or Blooket player tab to the AI provider you configure. The extension highlights a suggestion or uses the answer controls you enable. It supports Gemini, OpenRouter, and OpenAI, with local answer history and user-supplied API keys.

## Credits

UwU Kahoot AI is a substantially modified derivative of [kAIhoot](https://github.com/Gavri-dev/kAIhoot), developed by [@Gavri-dev](https://github.com/Gavri-dev). The kAIhoot project credits [QuizGPT](https://github.com/im23b-busere/QuizGPT), by [Erik Buser (@im23b-busere)](https://github.com/im23b-busere), as its original base.

Both upstream projects use MIT. Their copyright and license notices are retained in [LICENSES/MIT-PRIOR.txt](LICENSES/MIT-PRIOR.txt) and continue to govern upstream material. UwU Kahoot AI adds broader provider support, multi-key management, model selection, fallback routing, and changes to question handling, diagnostics, and the user interface.

For Kahoot, the host must enable **Show questions & answers on players' devices** for the player page to receive question text. When that setting is off, the extension cannot recover the hidden question from the player tab.

- 🎮 Handles the common Kahoot live question formats, including image questions.
- 🗂️ Connects to multiple open Kahoot and Blooket tabs; choose which tab's live state the popup displays.
- 🧠 Connects to Google AI Studio, OpenRouter, or OpenAI.
- ⚡ Can route exact True/False choice pairs through a strict, low-reasoning fast model, then retry with the primary model if the fast reply is malformed or fails.
- 🔁 Can try configured backup keys and models when a request is rate-limited or fails.
- 📊 Keeps local AI-answer counts, response-time averages, and recent question history; it cannot tell whether Kahoot marked an answer correct.
- 🎛️ Offers a compact popup, a full dashboard, and Classic or 3D scroll views.
- 🔐 Stores keys in this browser profile's extension storage; there is no project AI server.

> Question access depends on the host's Kahoot settings and the active player page. Answers from AI can be wrong; review suggestions before enabling automatic actions.

On Blooket, the current adapter supports visible text multiple-choice questions in the live player at `play.blooket.com`. Other question layouts or game modes may not expose choices in the supported format.

## Where it works

The formats below describe Kahoot support. Blooket support currently covers visible text multiple-choice questions in its live player.

| Area | What it does |
| --- | --- |
| Multiple choice and true/false | Matches a model answer against the choices on the player page. |
| Multiple select | Checks each choice and selects the matching set. |
| Pin and image questions | Sends question images to a configured vision model and can show or place a suggested point. |
| Jumble | Computes a tile order and can update the player controls. |
| Slider | Fits the suggested value to the page's range and step. |
| Open-ended | Trims the suggestion to the input limit and can enter it into the page. |

## My perfect stack

- **Extension:** Chrome Manifest V3, JavaScript modules, browser storage.
- **AI providers:** Google AI Studio (Gemini), OpenRouter, and OpenAI.
- **Resilience:** Ordered key/model backups, request timeouts, and provider-aware retry handling.
- **Interface:** Popup settings, a full-page dashboard, a dedicated stats page, and reduced-motion-aware animations.
- **Build:** Node's built-in tooling; no package dependencies are required.

## Signals

The **Stats** page records AI answers returned to the extension, average and total model response time, and recently answered questions. These counts do not confirm that an answer was submitted or marked correct by the game. Response time covers the AI request, including any provider fallback attempts; it excludes game page loading and configured answer delay. Stats stay in this browser's extension storage.

The model catalog shows the provider-reported details it can retrieve. Gemini speed is an estimate when the API does not return token counts. The extension cannot read Google's project-wide remaining quota; its Gemini panel shows this extension's local request counts and links to the provider's live quota page.

## Things it does

### Install

1. Extract the extension folder somewhere you plan to keep it.
2. Open Chrome's Extensions page and turn on **Developer mode**.
3. Choose **Load unpacked** and select the folder that contains `manifest.json`.
4. Open UwU Kahoot AI and choose a provider. Provider selection, fallback, and API key changes apply immediately; save model settings when you're ready.
5. Open a Kahoot or Blooket live player tab to see its session status.

### Configure provider keys and backups

Open **API settings** in the popup or dashboard. Choosing a provider, changing the fallback setting, and adding or removing API keys take effect immediately. Model, backup, reasoning, and fast-lane changes stay in the form until you select **Save model settings**. Add a key for each provider you want available and choose the provider/model order. Keys are saved locally in the current browser profile and are sent only to the provider selected for a request or fallback attempt.

The **Fast True/False lane** is enabled by default and can be turned off. It only applies when the player page exposes exactly the `True` and `False` choices and no image is needed. Automatic OpenRouter routing uses the fastest free model in its cached throughput catalog; Google AI Studio uses the quickest previously measured model, or Gemini 3.5 Flash-Lite before a speed check. A reply must be only `TRUE` or `FALSE`; otherwise the configured primary model answers normally. Choose a provider-specific override from the live model catalog when you want a different fast model.

Use the provider's own usage page to check current pricing and limits. A model appearing in the catalog does not guarantee that the model or your API key is free.

### Choose how answers appear

The popup's **Extension** switch pauses question detection, AI requests, and answer actions without removing your settings. Turn it back on to resume. The popup's **Behavior** section controls answer highlighting, automatic clicks, pin placement, answer delay, and quiet page feedback. Quiet page feedback hides the on-page status badge and error notices, answer highlights, pin and jumble markers, and delay countdowns. Popup status and debug details remain available, and configured answer actions continue.

## Numbers matter? ohhh yes.

The dashboard's live card shows the active question state. The dedicated Stats page gives the longer view: how many AI answers were generated, how long the AI took on average, and which questions received answers most recently. These measurements are stored on-device and are not uploaded as analytics.

## Project map

- `pages/` — popup, dashboard, and stats documents.
- `scripts/ai/` — question prompts, response parsing, provider settings, and request transport.
- `scripts/background/` — extension service worker and message routing.
- `scripts/content/` — Kahoot and Blooket page adapters, answer actions, feedback UI, and DOM helpers.
- `scripts/content/page-bridge/` — focused page-context bridge source modules; `npm run build` bundles them into the single classic script injected before Kahoot opens its WebSocket.
- `scripts/core/` — provider storage, key management, matching, model catalogs, routing, and usage accounting.
- `scripts/popup/` — popup orchestration, live-session UI, key manager, catalog, quota panel, and stats summary.
- `scripts/dashboard/` and `scripts/stats/` — page-specific controllers.
- `styles/` and `tools/` — extension styles, syntax checks, and the bridge build tool.

## Build and check

This extension uses Node's built-in tooling and has no package dependencies.

```sh
npm run build
npm run check
```

`npm run check` checks JavaScript syntax and verifies that the generated page bridge matches its source modules.

## Privacy and license

Question text and, when needed, a question image are sent directly to the configured AI provider. If fallback is enabled, a failed request can be sent to another configured provider. Each provider's privacy terms, pricing, and rate limits apply. The extension does not run a hosted AI backend or analytics service.

Do not share your browser profile or an unpacked extension folder with anyone who should not have access to your saved API keys. The project is not affiliated with Kahoot! Inc. New licensing for 2q9e-owned material is governed by the [2q9e Restricted AI Use License (RAUL-1.0)](LICENSE), a custom source-available license that excludes Anthropic-related use. Existing valid MIT grants and third-party licenses remain unaffected; the prior MIT text and notices are preserved in [LICENSES/MIT-PRIOR.txt](LICENSES/MIT-PRIOR.txt).
