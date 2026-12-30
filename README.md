# SRD DM Skill

A reusable standard operating procedure (SOP) for a proactive agent that runs a fifth-edition SRD game with web AI players.

This is an Agent Skill, not an application. It has no executable program, service account, or model API. It uses the agent's existing browser, file, scheduler, and random-number tools.

## Features

- Support for SRD 5.1 and 5.2.1.
- One player by default, with support for a party.
- One separate chat for each player.
- Gemini chat with a NotebookLM notebook.
- ChatGPT chat in a new project.
- A generic procedure for other web chat services.
- A neutral DM and a director who can change the story within the rules.
- Persistent private saves and deterministic recovery of recorded results.
- Scheduled game turns and periodic world reports.
- A finite main campaign with an original world or an authorized setting.

## Install

1. Copy the repository into the skill directory of your agent.
2. Load `SKILL.md` in the agent.
3. Give the agent access to the tools in the prerequisites.
4. Ask the agent to prepare a campaign.
5. Approve the campaign and its usage limits.
6. Ask the agent to start the campaign.

For agents that support [Agent Skills](https://agentskills.io/), use the skill installation method for that agent.

Do not enable a schedule only because you install this skill. Start a schedule after the director approves a campaign.

## Prerequisites

The agent needs browser access to the authorized player services. The agent needs a trusted random source, a durable scheduler, and private file storage.

Use a separate private Git repository for persistent saves. Do not put active saves in this public repository.

Check that each player can read the selected SRD. ChatGPT projects and Gemini notebooks can supply shared rules. Keep player chats separate and prevent cross-player context leakage.

## Files

| File | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Main agent instructions |
| [Campaign SOP](references/campaign.md) | Setup, role separation, turns, and chapter plans |
| [Rules and dice](references/rules.md) | Rule validation and adjudication |
| [Player channels](references/players.md) | Browser procedures and player prompts |
| [Save and resume](references/state.md) | Private file layout and recovery |
| [Schedule and reports](references/schedule.md) | Scheduled play and director updates |
| [Verification](references/verification.md) | Acceptance checks and a sample scenario |
| [License](NOTICE.md) | CC0 and SRD attribution |

## Writing specification

The English SOP follows the writing principles of ASD-STE100 Issue 9. It uses short sentences, active verbs, consistent technical terms, and ordered steps.

Technical terms include SRD game terms and web-service labels. The documents have no formal certification from ASD.

The campaign language can differ from the SOP language.

## Rules and license

The default rule document is SRD 5.2.1. The director can select SRD 5.1 instead. Do not combine mechanics from the two editions during a campaign.

Original SOP text is available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). SRD material remains under CC BY 4.0. See [NOTICE.md](NOTICE.md).

This project is compatible with fifth edition.
