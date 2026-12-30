<div align="center">

# Design Thinking Prompt Builder

**You do the thinking. The AI does the legwork.**

A browser-based guide that takes a rough idea to a complete project description.<br>
Built for the Design Thinking Workshop, NCSU Libraries Learning Spaces and Services.

[![HTML5](https://img.shields.io/badge/HTML5-single_file-0969da?style=flat-square&logo=html5&logoColor=white&labelColor=24292f)](index.html)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-bf8700?style=flat-square&logo=javascript&logoColor=white&labelColor=24292f)](index.html)
[![Dependencies](https://img.shields.io/badge/dependencies-none-2da44e?style=flat-square&labelColor=24292f)](#getting-started)
[![License: MIT](https://img.shields.io/badge/license-MIT-8250df?style=flat-square&labelColor=24292f)](LICENSE)

[Overview](#overview) · [Getting started](#getting-started) · [How it works](#how-it-works) · [Stages](#stages) · [Your data](#your-data)

</div>

---

## Overview

The Prompt Builder walks students and teams through a design-thinking process. At each stage you record your own thinking, and the app turns it into a structured prompt for Claude, Gemini or any other large language model (LLM). You paste the answer back, and later prompts build on it.

It works for software, hardware, art, events, academic research, services and other projects. The prompts adapt to the project type you choose.

> [!NOTE]
> The app does not call any AI service itself. You copy each prompt into the LLM of your choice.

## Getting started

No installation, build step, account or API key is needed.

```bash
git clone https://github.com/AkhilVaidya91/DT-Workshop.git
```

Then open `index.html` in a modern web browser. You also need access to an LLM. Web search is recommended for the research stages.

## How it works

```mermaid
flowchart LR
    A[Write your input] --> B[Copy the prompt]
    B --> C[Run it in an LLM]
    C --> D[Check the answer]
    D --> E[Paste it back]
    E --> F[Next stage]
```

1. **Start with your idea.** Give it a working name, a one-sentence summary and a project type.
2. **Choose your sections.** Include only the stages that apply to your project.
3. **Work through each stage.** Use the guiding questions, fill in your input, then copy the generated prompt. Prompts update as you type.
4. **Verify and paste.** Check facts, links and prices before pasting the response into the app.
5. **Build the final document.** Download `context.txt`, attach it to your LLM and paste the final prompt.

If an input is missing, the app explains how this weakens the prompt. A progress bar tracks completed sections.

## Stages

| # | Stage | What you get |
|:-:|---|---|
| 0 | **Idea** *(required)* | A clear starting point in your own words |
| 1 | **Audience** | Stories for at least three audience groups |
| 2 | **Background research** | Existing work similar to your idea |
| 3 | **Problems and gaps** | Reported problems and opportunities |
| 4 | **Differentiate** | A reframed idea and a 500-word description |
| 5 | **Interactions** | Flows based on your hand-drawn diagram |
| 6 | **Legal and ethics** | A starting checklist of rules to follow |
| 7 | **Cost** | Researched estimates and a budget |
| 8 | **Collaboration and help** | Possible mentors, partners and funders |
| 9 | **Final document** *(required)* | A context file and the final prompt |

Stages 1–8 are optional. Stage 3 depends on Stage 2, so the two are linked automatically.

<details>
<summary><b>Files you will use along the way</b></summary>
<br>

| File | When | Purpose |
|---|---|---|
| `midway_context.txt` | Stage 4 | Gives the LLM your idea and research so far |
| `context.txt` | Stage 9 | The full record of your selected stages |
| `final_prompt.txt` | Stage 9 | Optional copy of the final prompt |
| `*-checkpoint-*.json` | Any time | Backup of your project |

If your LLM cannot accept attachments, use the option that copies the context and prompt together.

</details>

## Your data

- Work saves automatically in your browser's local storage.
- **Save checkpoint** exports your project to a file. **Load** restores it, including on another computer.
- **Start a new project** clears the saved work, so save a checkpoint first.
- Anything you paste into an LLM is handled under that provider's privacy terms. Avoid sharing sensitive personal information.

> [!IMPORTANT]
> AI responses can be wrong or out of date. Verify sources before relying on them. The legal and ethics stage is not legal advice.

## Project structure

```text
DT-Workshop/
├── index.html        # The Prompt Builder: markup, styles and logic
├── idea-generator/   # Separate companion scripts
├── LICENSE
└── README.md
```

## License

Released under the [MIT License](LICENSE). © 2026 Akhil Vaidya.
