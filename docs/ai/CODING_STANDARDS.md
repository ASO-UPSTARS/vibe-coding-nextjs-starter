# Coding Standards

## General

- Prefer composition over inheritance.
- Prefer functions over classes.
- Avoid premature abstraction.
- Remove dead code.
- Keep files focused.

## Components

- One component per file.
- Extract reusable logic into hooks.
- Prefer controlled components.

## Functions

- Small and deterministic.
- Avoid side effects.

## Imports

- Group imports.
- Remove unused imports.

## Errors

- Never swallow exceptions.
- Provide actionable error messages.

## Logging

- Never use console.log in production code.

## Comments

Only explain "why".

Never explain "what".

## Naming

Components: PascalCase
Hooks: useXxx
Utilities: camelCase
Constants: UPPER_CASE
Types: PascalCase
