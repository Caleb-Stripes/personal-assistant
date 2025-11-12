# Starting a conversation with GitHub Copilot

Quick, clear prompts get the best results. Use plain language and include context.

## Quick start
- Greet briefly (optional): "Hi Copilot" or jump straight to the request.
- State the goal: one sentence describing what you want.
- Add constraints: language, framework, style, or output format.
- Provide examples or input data when available.

<!-- ABOVE THIS LINE SHOULD GET YOU GOING, BELOW IS JUST EXTRA KNOWHOW -->

## Prompt templates
- Problem description:
    ```
    Help me implement <feature> that does <goal>. Use <language>, target <framework>.
    ```
- Refactor or improve:
    ```
    Refactor this function for readability and performance: <paste code>.
    ```
- Ask for explanation:
    ```
    Explain what this code does and why: <paste code>.
    ```

## Good to include
- Desired language and runtime (e.g., "Python 3.11", "Node 18").
- Input/output examples or edge cases.
- Expected file structure or function signatures.
- Any libraries or constraints to avoid.

## Follow-ups
- Ask for tests, edge-case handling, or alternative approaches.
- Request smaller changes incrementally (e.g., "Now add error handling").

## Troubleshooting
- If output is off-topic, restate constraints and show a minimal reproducible example.
- Ask for step-by-step or line-by-line explanations if unclear.

Examples:
```
Create a TypeScript function that fetches JSON from /api/data, validates keys "id" and "name", and returns a typed result.
```

Keep prompts concise and iterative for best results.