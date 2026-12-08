# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a custom agent team for Mona's Project Pulse dashboard.

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the specialist agents, turns the Planner's research into ordered phases, assigns non-overlapping file scopes, and verifies that the integrated dashboard hangs together.
- **Agent definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies implementation dependencies and edge cases, and produces a practical, ordered plan with file assignments and validation expectations.
- **Agent definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements the dashboard's application code and required run configuration with clear structure, explicit errors, deterministic behavior, and testable changes.
- **Agent definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs the polished, responsive UI/UX, including accessibility, information hierarchy, project cards, status badges, priority treatment, and deterministic dashboard CSS hooks.
- **Agent definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## How the team works

The Orchestrator receives Mona's Project Pulse requirements and delegates research to the Planner. The Planner returns an implementation plan with file ownership, dependencies, parallel work, and validation expectations. The Orchestrator then phases the work, keeping overlapping file scopes separate. The Designer establishes the dashboard's visual and interaction structure, while the Coder implements the application logic and supporting configuration within assigned files. The Orchestrator checks that both specialists' changes integrate coherently and reports the final result. Git operations remain controlled by the learner through Copilot CLI prompts.
