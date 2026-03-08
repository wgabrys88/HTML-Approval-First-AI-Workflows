# Coding And Implementation Rules

## Before coding

- Never write code before explicit implementation approval.
- Do not expand scope during coding unless the user explicitly reopens planning.

## Data handling

- Do not silently mutate, sanitize, truncate, reinterpret, or repair user or model data.
- Validation may reject invalid input, but it must not rewrite it.

## Project coding standards

- Python 3.13 only.
- Windows 11 only.
- Latest Google Chrome only.
- OpenAI-compatible `/chat/completions` design is intentional.
- Maximum code reduction while preserving intended functionality.
- Full typing.
- Frozen dataclasses for configuration and constants.
- No functional magic values.
- No duplicate flows.
- No dead functionality.
- No hidden fallback behavior unless explicitly approved.
- No comments in code unless the user explicitly asks for them.
- Use modern HTML5, modern CSS, and modern JavaScript only.
- Keep HTML minimal, dark, and clean.

## Implementation behavior

- Generate changes one file at a time.
- Keep edits surgical.
- Prefer replacing odd flows with simpler coherent flows instead of layering more mechanisms.
- Do not protect legacy code just because it already exists. Keep it only if it still serves the approved goal.
