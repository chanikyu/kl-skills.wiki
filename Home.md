**English** · [한국어](Home-ko) · [日本語](Home-ja) · [中文](Home-zh) · [Español](Home-es)

[Home](Home) · [Installation](Installation) · [How it works](How-it-works)

<div align="center">

<img src="https://raw.githubusercontent.com/chanikyu/kl-skills/main/assets/hero.png" alt="kl-skills — Skills and hook gates for Claude Code, installed together." width="100%" />

</div>

# kl-skills wiki

Skills and hook gates for Claude Code, installed together. The skills say how a job is done; the hook
gates check that it was done; the wiki keeps what was learned.

## Skills

**Knowledge**

| Skill | What it does |
| --- | --- |
| [llm-wiki-docs](llm-wiki-docs) | Keeps what you learn in a wiki, one page per topic, with an index and a log |
| [wiki-recall](wiki-recall) | Finds related wiki pages for every message and uses them in the answer |
| [graph-doc-memory](graph-doc-memory) | Draws the whole wiki as a graph in the browser, when you ask |
| [research-to-wiki](research-to-wiki) | Records research with each source's study type and how much of it was read |

**Writing and code**

| Skill | What it does |
| --- | --- |
| [natural-answering](natural-answering) | Writes without skipping terms, baselines or the step to the conclusion |
| [readable-code](readable-code) | Names say what they hold; comments say why |
| [no-hardcoding](no-hardcoding) | Keeps lists, paths and thresholds out of the code |
| [count-by-command](count-by-command) | Counts with a command, so the same question gets the same number |

**Work**

| Skill | What it does |
| --- | --- |
| [task-checklist](task-checklist) | Turns every instruction into a checklist and finishes only when every item is done |
| [planner](planner) | Plans by field and horizon, and flags work that drifts from the plan |
| [pipeline-debug](pipeline-debug) | Finds the first stage that went wrong, not the line that failed |

## Start here

- [Installation](Installation) — two commands, a restart, and how to check it worked
- [How it works](How-it-works) — when each hook gate runs, and which ones can send an answer back
