---
description: "Search for existing code before new code; duplication, dead code, size limits"
---

# Reuse of code

- Before you create a widget, a service, a model, a helper, or reusable logic, search for an existing one. Search in this order:
  1. The packages of `/Users/ziby/Projects/Flutter/flutter_my_library`: `my_library`, `my_ads`, `my_purchases`, `my_analytics`, `my_tts`, `my_images`.
  2. `lib/` of the current project.
- Write new code only if no suitable one exists.

## Duplication

- Extract repeated logic into one function.
- Extract a repeated widget tree into one widget class. Do not use a method that returns a widget.
- Remove dead code, unused parameters, and unused imports from the code that you change.

## Size

Apply these limits to new and changed code. Do not apply them to generated files.

- Keep each function and each `build` method below 50 lines.
- Keep each file below 400 lines.
- Use early returns. Keep the nesting of control flow at 4 levels or less.
