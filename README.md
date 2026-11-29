# AETHER LAB // Ultimate LLM Playground

A client-side LLM engineering & prompt exploration workstation inspired by **Google AI Studio** and **Mistral AI**.

## Files
- [llm-playground.html](llm-playg/llm-playground.html) — Complete single-file playground (no build step, no bundled API keys).
- [perplexity-engine/index.html](perplexity-engine/index.html) — Token-probability & perplexity explorer.

## Key Features in AETHER LAB
- **4 Interactive Modes**:
  - **Chat**: Multi-turn streaming conversation with system instructions, 1-click personas, and Chain-of-Thought trace cards.
  - **Compare A/B Arena**: Side-by-side Model A vs Model B race (defaults to `Llama 3.3 70B Versatile` vs `Llama 3.1 8B Instant`) with independent **Temp**, **Max Tokens**, **Reasoning** (`low` / `medium` / `high` / `(std)`), **JSON mode**, live **Latency / Speed / Input / Output** telemetry, and winner selection.
  - **Few-Shot Table**: Google AI Studio–style Input/Output example pairs with a live test-case evaluator.
  - **Freeform Lab**: Raw text/code completion canvas.
- **Sampling Lab**: Interactive **Temperature**, **Top P**, **Top K**, and **Max Output Tokens** sliders with a live candidate-token probability visualizer.
- **Prompt Doctor**: Real-time prompt quality meter (`0–100%`) checking role, task clarity, structure, and constraints.
- **Multi-Provider + Bring Your Own Key**: Supports **Google Gemini**, **Mistral AI**, **Groq LPU**, and **OpenAI** (keys stay in your browser), plus **Simulator Mode** to explore without a key.
- **`</>` Get Code Modal**: Copy-ready **cURL**, **Python**, and **JavaScript** snippets synced to your current settings.

## Run Locally
```bash
python3 -m http.server 3000 --directory /Users/architapandey/Desktop/snai_projects/llm-playg
```
Open `http://localhost:3000/llm-playground.html`.
