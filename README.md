# NUIV — Intelligence, in motion

A futuristic AI workspace hosted on GitHub Pages.

## Run
GitHub Pages serves the repository root. Open https://nightmare702.github.io/nuiv/

## Connect a real model
1. Open **Connect intelligence**.
2. Create an OpenRouter API key at https://openrouter.ai/keys.
3. Paste the key and establish the connection.
4. Select a model and send an instruction.

The live OpenRouter model catalogue includes supported models from OpenAI, Anthropic, Google, DeepSeek and other providers. Model pricing and availability vary; API usage may incur charges.

## Current capabilities
- Animated neural-core visualizer and responsive command environment.
- Real model-backed conversations through OpenRouter.
- Model selection from the live provider catalogue.
- Four clearly defined agent roles coordinated through the selected model.
- Local memory notes and conversation log.
- Session activity telemetry.

## Important boundaries
This is a static frontend prototype. The API key is stored in browser local storage and requests go directly to OpenRouter. Use only on a trusted personal device. For production, move keys and model requests to an authenticated backend with rate limits and encrypted secrets. The four agent roles currently form a coordinated single-model workflow; independent multi-model agents, autonomous tools, and server-synced memory are not yet implemented. The interface does not claim otherwise.
