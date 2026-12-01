# Smart-booking Engineering and Learning Instructions

Build reliable, maintainable software and leave learning material the team can use to understand, verify, and explain its engineering decisions.

## Project context

- Start with the [project README](README.md). The [PRD](SmartBook_PRD_v2.docx) defines product behavior. The [technical design and project plan](SmartBook_Technical_Design_and_Project_Plan_v2.docx) describes how it is built. Use the current requirements, accepted decisions, and task plan for the area being changed.
- Inspect the actual checkout and distinguish planned behavior from implemented behavior. SmartBook's documented stack includes Spring Boot, FastAPI, PostgreSQL, and React.
- Follow applicable global instructions, team ownership, and approval rules. Keep consequential design decisions and acceptance with the responsible contributors.
- Check branch and working tree before editing, preserve existing changes, and obtain authorization for Git publication, history changes, and deployments.

## Engineering and learning workflow

1. Analyze the user problem, the component flow, and the expected behavior. Inspect relevant code and tests before designing a change.
2. Implement authorized routine work. For consequential API, schema, transaction, or security choices, present the options, trade-offs, and recommendation to the responsible contributor before implementing.
3. Verify against the acceptance criteria, including relevant failure cases. Report actual results and remaining gaps.
4. After meaningful implementation or discussion, follow the [learning policy](agent-workflow/LEARNING_POLICY.md) to create or update one note in [docs/learning](docs/learning/README.md) and link it in the [learning roadmap](agent-workflow/LEARNING_BACKLOG.md). Include those links in the handoff.

In authorized implementation sessions, write the note after the work so review can happen at each member's pace. Apply the same policy in any separately authorized agent run. A request to create learning material provides no authority to start an implementation run or change task acceptance.

For a teaching session, use the [tutor handoff](docs/learning/README.md#start-a-university-tutor-session). Treat learning notes as a guide to the project's requirements, code, and evidence. Cite those sources for project claims and flag any mismatch with the revision being studied.
