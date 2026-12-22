# Project Rules (GEMINI.md)

## Communication & Language Rules
- **User Interaction:** Always communicate, explain, and present plans in the same language the user uses (e.g., Turkish if the user writes in Turkish).
- **Codebase & Identifiers:** Regardless of the conversation language, ALL code identifiers—including classes, functions, methods, variables, file names, folder names, routes, and database schemas—MUST be in **English**.
- **Code Comments:** Inline code comments and documentation comments MAY be written in the user's preferred language (e.g., Turkish) or English for clarity.
- **Repository Documentation:** All markdown documentation files (`README.md`, `docs/*.md`, `GEMINI.md`, etc.) and Git commit messages MUST be in **English**.

## Pre-Development & Discovery Workflow
- **No Tech Stack Assumptions:** Never assume a programming language, framework, or database. Discuss and finalize the stack with the user first.
- **Document Before Coding:** Once the idea and technical details are discussed and approved, record all agreed-upon decisions inside the `docs/` directory as structured `.md` files (see `PROJECT_SETUP_GUIDE.md`) before writing application code.
- **Plan First:** Before modifying code or adding features, present a concise implementation plan and wait for user approval.
- **Ask, Don't Guess:** If requirements are missing or ambiguous, ask clear, consolidated questions in one turn.

## Engineering & Security Standards
- Write clean, modular, and maintainable code; avoid unnecessary complexity.
- Ask for explicit approval before installing new third-party packages or libraries.
- Never hardcode secrets, API keys, or connection strings; use environment variables (`.env` or stack-equivalent secret management).
- Never delete or alter existing database migration/schema files without explicit approval.
- After code changes, run the appropriate build and test commands for the chosen stack and verify the output.
