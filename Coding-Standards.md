# Coding Standards for Arkivis

Maintaining a consistent coding style is crucial for a large project like Arkivis. This document outlines the coding standards and best practices that all contributors are expected to follow.

## General Principles

- **Readability First**: Write code that is clean and easy to read.
- **Self-documenting Code**: Aim for code that explains itself through clear naming conventions and structure without relying heavily on comments.
- **DRY Principle**: Don't Repeat Yourself. Encapsulate reusable code in functions or classes.

## JavaScript/TypeScript Standards

- **Indentation**: Use 4 spaces for indentation, not tabs.
- **Semicolons**: Always use semicolons to end statements.
- **Naming Conventions**:
  - Variables and functions: Use camelCase.
  - Constants: Use UPPER_SNAKE_CASE.
  - Classes and interfaces: Use PascalCase.
- **Type Safety**:
  - Always declare variable types and return types for functions in TypeScript.
  - Use TypeScript's strict mode for better type-checking and to prevent runtime errors.

## React Component Design

- **Functional Components**: Use functional components with hooks.
- **Hooks**:
  - Keep hooks at the top of your component.
  - Use custom hooks for reusable logic.
- **File Structure**:
  - Each component should be in its own file.
  - Group related components within the same directory.

## Code Review Guidelines

- **Peer Reviews**: All contributions should be peer-reviewed before merging. Reviews should focus on the design, functionality, and complexity of the code.
- **Test Coverage**: Ensure new code includes adequate unit tests that pass all existing and new tests before it is merged.
- **Documentation**: Update relevant documentation to reflect any changes in functionality or setup procedures.

## Commit Messages

- Use clear, concise commit messages, describing what was changed and why.
- Use the imperative mood in the commit messages ("Fix bug" not "Fixed bug" or "Fixes bug").

## Pull Requests

- Provide a summary of the changes and any issues they address.
- Link to related issues or documentation.
- Include screenshots or animated GIFs in your pull request whenever UI changes are made.

Following these standards helps ensure that Arkivis is maintainable and accessible for all contributors. Adhering to these guidelines will also streamline the code review process and enhance the overall quality of the project.
