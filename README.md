# NUIV — Intelligent Multi-Model AI Workspace

NUIV is a browser-based AI workspace for model-backed chat, multi-model comparison, editable user memory, and lightweight task planning.

## Live app
https://nightmare702.github.io/nuiv/

## Start using it
1. Open **Workspace settings**.
2. Create an API key at https://openrouter.ai/keys.
3. Paste the key and choose **Save key & load models**.
4. Choose a model, then start a conversation.
5. Open **Compare models** to send the same prompt to three models.

OpenRouter provides a live catalogue of supported models, including models from OpenAI, Anthropic, Google, DeepSeek and other providers. Model availability, pricing and context limits are determined by the provider. Requests may incur charges.

## Current features
- Responsive dark workspace UI.
- Live OpenRouter model catalogue and model selection.
- Multi-turn model-backed conversations.
- Three-model side-by-side comparison.
- General, deep-reasoning, planning and software-engineering prompt modes.
- Browser-local conversation history, editable memory notes and task board.
- API key is not included in source code or Git commits.

## Security and limitations
This is a static GitHub Pages application. The API key is stored in the current browser's local storage and requests go directly to OpenRouter. This is suitable for a personal prototype on a trusted device, not a shared or managed device. Anyone with access to the browser profile may be able to use the saved key. For production use, implement a server-side API with authentication, rate limits, encrypted secret storage and per-user authorization.

Memory and conversations are browser-local; they do not sync between devices. The task board is a local checklist, not an autonomous agent executor. NUIV does not currently access your computer, files, email, accounts or execute external actions.

## Development
No build step is required. The app uses plain HTML, CSS and JavaScript and can be hosted on GitHub Pages from the repository root.
