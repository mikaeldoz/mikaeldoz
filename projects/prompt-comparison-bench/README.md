# Prompt Comparison Bench

A repeatable, browser-based way to compare two candidate model outputs against the same test case.

## What it does

- Stores the exact prompt and expected behavior for a test case.
- Accepts two pasted responses, such as outputs from different prompts or models.
- Applies the same four human-scored criteria to both candidates: instruction following, factual grounding, relevance, and clarity.
- Displays comparable 0–100 scores and the score difference.
- Saves up to 50 comparisons in browser local storage and exports the history as JSON.

## Run it

Open `index.html` in a modern browser. No dependencies, API keys, or server are required.

## Limitations

The tool does not run prompts, call an LLM, or automatically verify factual claims. Scores are reviewer-entered judgments. A fair comparison depends on using the same test prompt and success criteria for both candidates.

## Technology

HTML, CSS, vanilla JavaScript, and browser local storage.
