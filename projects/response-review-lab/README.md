# Response Review Lab

A browser-based human evaluation tool for reviewing an AI-generated answer against a transparent rubric.

## What it does

- Captures the original prompt, model response, and optional reference material.
- Scores factual accuracy, instruction following, relevance, completeness, and clarity.
- Applies visible weights to produce a 0–100 score.
- Keeps safety and policy status separate from the numeric quality score.
- Records reviewer notes and exports a JSON evaluation record.
- Includes a sample arithmetic case with an intentional factual error.

## Run it

Open `index.html` in a modern browser. No build step, dependency installation, API key, or server is required.

## Design decisions and limitations

Ratings are deliberately entered by a human reviewer. The tool does not claim to verify facts, infer intent, or judge policy compliance automatically. Reviewers should consult reliable references and explain the evidence behind important scores.

## Technology

HTML, CSS, and vanilla JavaScript.
