## assistant-ui

This project uses assistant-ui for chat interfaces.

Documentation: https://www.assistant-ui.com/llms-full.txt

## Table of Contents
- [Project Overview](#project-overview)
- [Behavioral Guidelines](#behavioral-guidelines)
- [Key Patterns](#key-patterns)
- [Glossary](#glossary)
- [Contributing](#contributing)

## Project Overview
A lightweight React wrapper for Assistant Runtime that provides a consistent chat UI and developer experience.

## Behavioral Guidelines
*Tradeoff: These guidelines bias toward caution over speed. For trivial tasks, use judgment.*

### 1. Think Before Coding
- **State assumptions.** If uncertain, ask.
- **Surface trade‑offs.** Present alternatives instead of picking silently.
- **Question clarity.** If something is unclear, stop, name the confusion, and ask.

### 2. Simplicity First
- **Minimum code.** Solve the problem with the fewest lines possible.
- **No speculative abstractions.** Avoid unnecessary generic code.
- **Avoid over‑engineering.** No extra features or configurability unless requested.
- **Error handling.** Only handle realistic error cases.

### 3. Surgical Changes
- **Touch only what you must.** Clean up only your own mess.
- **Preserve existing code.** Don’t improve adjacent code or formatting.
- **Match style.** Use the repository’s existing conventions.
- **Remove orphaned artifacts.** Delete imports/variables/function‑scoped code that your changes create.

### 4. Goal‑Driven Execution
- **Define success criteria.** Loop until verified.
- **Transform tasks** → e.g., “Add validation” → “Write tests for invalid inputs then make them pass”.

## Key Patterns
- **AssistantRuntimeProvider** – use at the root of the app.
- **Thread component** – full‑screen chat interface.
- **AssistantModal** – floating chat widget.
- **useChatRuntime hook** – AI SDK transport integration.

## Glossary
| Term | Definition |
|------|------------|
| **AssistantRuntimeProvider** | Component that provides the runtime environment for Assistant calls. |
| **Thread** | The main chat UI component. |
| **AssistantModal** | The floating overlay chat widget. |
| **useChatRuntime** | Hook that connects the UI to the runtime. |

## Contributing
> If you’d like to contribute, please open an issue first to discuss the change.