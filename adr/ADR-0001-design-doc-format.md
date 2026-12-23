# ADR-0001: Store design docs with source and PNG

## Status

Accepted

## Context

Design diagrams must be easy to review visually while remaining editable and traceable.

## Decision

Store PlantUML source (`.puml`) alongside exported PNG files under `uml/`. Markdown files provide checklists and evaluations.

## Consequences

- PNG images are easy to view in GitHub and pull requests.
- `.puml` sources keep diagrams editable and text-diff friendly.
