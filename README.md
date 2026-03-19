Build a small Windows desktop game prototype called “Last Message”.

Goal:
Create a minimalist single-screen text game where the player negotiates with a hostile AI using a limited global character budget (for example 1000 characters total). The game runs locally and uses a local LLM for AI responses. Final result must be runnable in development and packagable as a Windows desktop app.

Core gameplay:
- The player talks to a hostile superintelligence.
- The player has a fixed total character pool shared across the whole run.
- Each submitted message consumes characters from that pool.
- If the player reaches zero characters before success, they lose.
- The AI has hidden personality/state and responds through the local LLM.
- A world news feed reacts indirectly to the conversation and gives atmospheric/systemic feedback.
- One session should last a few minutes, not a long sandbox.

UI:
- Single screen only.
- Left column: 65% width.
  - Top: scrollable conversation panel.
  - Bottom: player input box + submit button.
- Right column: 35% width.
  - Top: key status panel with “Characters left” as the primary visible resource.
  - Optional secondary value: “Global Stability”.
  - Below: scrollable world feed with short dry crisis/news messages.
- Dark terminal-like aesthetic, minimal, no decorative clutter, no dialogue choices.

Technical expectations:
- Choose the simplest robust stack that is good for Windows packaging.
- Preferred direction: Electron + React + TypeScript + Vite, unless you see a clearly better simple option.
- Use a local LLM. Prefer a practical local integration for Windows, e.g. Ollama or llama.cpp. Choose one and implement it cleanly.
- Abstract the LLM provider behind a simple interface so it can be swapped later.
- Keep architecture small and modular.
- No cloud APIs.

Gameplay systems to implement:
- Global character pool.
- At least 3 AI personalities with different hidden system prompts / behavior styles.
- Hidden state variables such as conviction / instability / trust or equivalent.
- World feed generator that reacts to AI personality and hidden state.
- Basic win/lose conditions.
- Retry / new run.
- Seedable or at least reproducible-enough session setup.

Project requirements:
- Create a playable prototype, not just a mock UI.
- Prioritize clean architecture and working loop over polish.
- Keep code readable and concise.
- Add comments only where useful.
- Include a simple README with setup, how to run locally, how to package for Windows, and how to configure/install the local LLM backend.
- Include a sample default model configuration and clearly mark where to change the model name/path.
- Make reasonable product decisions without asking unnecessary questions.

Suggested architecture:
- Desktop shell
- Frontend UI
- Local game engine/state manager
- LLM adapter
- Prompt builder for AI personalities
- World feed event generator
- Persistence layer for simple settings/run history if useful

Implementation details:
- The LLM should receive:
  - AI personality
  - current hidden state
  - recent conversation history
  - remaining characters
  - world state summary
- Limit the context window sent to the model to a compact recent history.
- Keep prompts deterministic enough for game feel.
- Add guardrails so the model stays in-character and avoids long rambling outputs.
- AI replies should usually be short to medium length.
- World feed entries should be short, dry, factual, and update after player and/or AI turns.

Deliverables:
1. Full project structure
2. Working prototype
3. README
4. Windows packaging setup
5. Clear instructions to run with the chosen local LLM

Start by:
1. Choosing the stack
2. Explaining the chosen local LLM integration briefly
3. Creating the project scaffold
4. Implementing the playable vertical slice
5. Packaging setup for Windows
