# Pedagogical Agents

This is a place to share agents that have a pedagogical purpose and live inside GitHub repositories. The ambition is to make it easy to browse available agents by subject area and contribute your own agents.

## Why?

Agents are very easy to make. Just plaintext in a file. Anyone with a pedagogical vision can leverage AI without requiring technical skills. The important part is making sure they can operate where the students do their work. 

## Where?

For programmers, this is trivial as our main entry-level tools, like Microsoft's VS Code or GitHub's Codespaces, already have agent harnesses built into them that can bring your ideas to life directly where the student is solving their assignment. Eventually, other tools will embrace this design approach and implement harnesses themselves. The harder parts we still have to figure out, such as is learning with agents effective?

## How?

- First, check out an example from the table below.
- Second, try it out yourself! Each one is a template repository: make a task repo from it, add your task, and the agent is already there when the student opens it.
- Third, invent your own or try another here.

## Agents to start with

Each agent is one plain-text spec that works with the student's own AI tool (Claude Code, GitHub Copilot and others). They are independent, so a course can use any one alone.

| Agent | When the student uses it | What it does |
| --- | --- | --- |
| [MiLLy](https://github.com/Pedagogical-Agents/milly) | Before or after an attempt | Quizzes the student about the task and their solution, one question at a time, until they have mastered it. |
| [LiMMy](https://github.com/Pedagogical-Agents/limmy) | While working | Helps the student understand the task and get unstuck, without doing the work for them. |
| [TaLLy](https://github.com/Pedagogical-Agents/tally) | Before handing in | Takes a last look and checks that everything the task asks for is there. It is not a grader. |

## Subject Areas

- [General Purpose Agents](https://github.com/Pedagogical-Agents/General-Purpose-Agents)
