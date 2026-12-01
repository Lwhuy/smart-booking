# Smart-booking Learning Notes

Use the [learning roadmap](../../agent-workflow/LEARNING_BACKLOG.md) to find feature notes and choose a study order. Each note explains the problem, traces the relevant code, and gives evidence you can reproduce.

To add or update a note after meaningful work, follow the [learning policy](../../agent-workflow/LEARNING_POLICY.md), use a descriptive feature filename, and link the note from the roadmap. Each note points to the sources for its project claims.

## Start a university tutor session

In Orca or Gemini, paste your University Learning Tutor prompt and set the subject to the feature or concept you want to study. Provide the relevant note and the roadmap entry, plus the source files or excerpts cited by the note if the tutor cannot read the repository. Append this to the prompt.

```text
Subject: [Smart-booking feature or concept]

Start with the supplied learning note and roadmap entry. Follow their references
to the project requirements, design, code, and evidence. Cite the source for
project claims and tell me which sources you could not inspect.

In your first reply, orient me in Vietnamese and preserve important English
terms. Show the problem, the concept relationships, and what I need to know
first. Recommend the first topic and wait before beginning the detailed lesson.
Once we start, teach one concept at a time and ask me to predict, compare, or
apply something before showing the answer.
```
