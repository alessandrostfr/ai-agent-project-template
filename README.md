# AI Agent Project Template

Reusable documentation template for AI-assisted software projects.

This template defines how AI agents should work inside a repository while keeping the human developer in control.

## Included files

- AGENTS.md: general rules for all AI agents.
- CLAUDE.md: Claude Code specific instructions.
- docs/WORKFLOW.md: human-in-the-loop development workflow.
- docs/VALIDATION.md: validation checklist.
- docs/SECURITY.md: privacy and security rules.
- docs/AGENT_ROLES.md: recommended agent roles.

## How to use

Copy these files into the root of a project.

Example commands:

cp ~/Projects/templates/ai-agent-project-template/AGENTS.md .
cp ~/Projects/templates/ai-agent-project-template/CLAUDE.md .
cp -r ~/Projects/templates/ai-agent-project-template/docs .

Then review and adapt the files to the specific project.

## Principles

- The human developer is the orchestrator.
- Agents must inspect before editing.
- Agents must propose a plan before making changes.
- Changes must be small and reviewable.
- Validations are mandatory before commits.
- Real company or customer data must not be used in prompts, examples, tests, or documentation.
