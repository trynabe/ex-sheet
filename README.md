# Exam Cheat Sheet

**An agent skill for Codex that creates exam cheat sheets from your own course materials.** It is designed for quick lookups, whether you need lab commands, formulas for calculation-heavy courses, or a side-by-side comparison of conditions in a theory course.

The default is **two portrait A4 pages printed double-sided on a single sheet**. Topics are grouped into boxes for quick reference, figures sit next to the relevant formulas or commands, and the print layout is checked before delivery. You can specify a different paper size, page count, language, or file format for each request.

[View the two-page sample PDF](examples/demo-sheet.pdf) · [Open the sample source notes](examples/demo-notes.md) · [Learn how to build your own skill](docs/first-skill.th.md)

![Sample A4 cheat sheet for Cache and Pipeline](examples/preview.png)

## 1. How the Skill Works

A skill is a folder with a `SKILL.md` file that gives Codex a repeatable workflow. Its `name` is how you invoke the skill, and its `description` tells Codex which tasks the skill is suited for. The rest of the file explains how to find sources, select content, lay out the sheet, and check the result before delivery. [OpenAI guide to building skills](https://learn.chatgpt.com/docs/build-skills) · [Agent Skills Specification](https://agentskills.io/specification)

## 2. Install in Codex

**For all projects on Windows**

1. On GitHub, select **Code → Download ZIP** and extract the archive. If Git is installed, you can also run `git clone https://github.com/trynabe/ex-sheet.git`.
2. Open the extracted or cloned repository and find `skills/exam-cheat-sheet`. Copy the entire `exam-cheat-sheet` folder so that the template and reference files are included.
3. In File Explorer, open `%USERPROFILE%\.agents\skills` and paste the folder there. If the path is missing, create `.agents` and then `skills` inside your user folder.
4. Start a new chat in Codex and type `$exam-cheat-sheet`, or type `$` and select the skill.

After installation, this is what the folder layout should look like under your user folder. [OpenAI guide to local skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```text
.agents/skills/
└── exam-cheat-sheet/
    ├── SKILL.md
    ├── assets/a4-print.html
    └── references/print-checks.md
```

**For a single project** — Put the same folder in the project's `.agents/skills/` directory, then open that project in Codex. If you already installed a copy with the same name, use one copy so you know which files you are editing. [OpenAI guide to local skill locations](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 3. Try It for the First Time

Open this repository as your workspace in Codex and send the following prompt.

```text
$exam-cheat-sheet Create a cheat sheet in Thai on Cache and Pipeline.
Use examples/demo-notes.md and the figures linked in that file as sources.
Produce a two-page portrait A4 PDF for double-sided printing on one sheet.
Include formulas, worked substitutions, and a way to check the answer for each topic.
```

The sample PDF shows one possible layout. A sheet generated in your chat may arrange the boxes differently. Check the figures and calculations, verify the image sources, and confirm that the result has the requested page count.

**Try it with your own course**

```text
$exam-cheat-sheet Create a cheat sheet for [course] on [chapter or lab].
Use [file or folder name] as the source, including images from the relevant material.
Produce [a two-page A4 PDF / Markdown / another format].
Emphasize [commands and expected results / formulas with worked examples / tables comparing conditions].
```

| Type of material | What to keep together |
| --- | --- |
| Practical lab | Diagram or screenshot → where to enter the command → actual command → expected result |
| Calculation | When to use the formula → what the variables mean → substitution → unit check |
| Theory | Definition → comparison table → example showing the difference |

## 4. What Each File Does

| File | Edit it when you want to |
| --- | --- |
| [`SKILL.md`](skills/exam-cheat-sheet/SKILL.md) | Change the instructions or workflow the skill follows each time. |
| [`assets/a4-print.html`](skills/exam-cheat-sheet/assets/a4-print.html) | Change the colors, fonts, margins, or appearance of the topic boxes. |
| [`references/print-checks.md`](skills/exam-cheat-sheet/references/print-checks.md) | Change the PDF checks or the steps for handling overflow. |
| [`examples/`](examples/) | Add a test case or update the demo. |
| [`docs/first-skill.th.md`](docs/first-skill.th.md) | Learn how to write a `SKILL.md`, edit the repository, and push changes to GitHub. |

## 5. Troubleshooting

- **The skill does not appear** — Check that `SKILL.md` is directly inside `exam-cheat-sheet/` and that the folder name matches the file's `name`. Then open a new chat in the project.
- **The source files cannot be found** — Open the course folder as your workspace or attach the relevant files in the chat. If a folder contains material for several courses, specify the course and lesson number.
- **The PDF spills onto a third page** — Keep the topics most likely to appear on the exam, condense repeated explanations, and let wide tables use the full page width. Render again and check the page at its actual size.
- **The back side prints upside down** — Select portrait A4, print on both sides, flip on the long edge, and print at actual size (100%).

See how to turn the sample cheat sheet into a skill of your own in the [guide to building a skill from scratch](docs/first-skill.th.md).
