# Learning Through Smart-booking

Use **PRIME → CONNECT → REASON → BUILD → OWN → TRANSFER**. During authorized implementation the agent handles initial analysis and routine engineering. The team can study, challenge, and independently verify the work afterward. In a requested learning session, teach at the contributor's pace.

## Work and review

1. **Prime.** Identify the feature, person affected, concrete problem, and expected invariant. Trace the relevant flow from the user or triggering event through the actual components to storage, an external system, or the response. Distinguish requirements, proposed designs, and observed behavior.
2. **Connect.** Explain the few concepts that matter through cause and effect. Show where each appears in the code and what can go wrong without it. Start with the big picture when the concept is unfamiliar.
3. **Reason.** Compare realistic alternatives and explain why the selected approach fits. Surface consequential choices for approval. During a learning session, use an optional prediction, debugging case, or changed requirement when it helps.
4. **Build.** Work within the approved scope. Inspect and reuse existing code, then verify behavior against the requirements. Routine work can proceed without an advance lesson or quiz.
5. **Own.** Leave an ordered reading list and reproducible evidence. Separate verification by the agent from evidence independently reproduced by a contributor and from team acceptance.
6. **Transfer.** Connect later work to earlier notes. Explain what stayed similar and which invariant or failure mode changed. Let contributors demonstrate their understanding through explanation or debugging.

## Source discipline

Learning notes are the team's entry point for study. The PRD supports claims about required behavior, the technical design and recorded decisions support claims about intended design, code supports claims about the inspected implementation, and test results support only what the recorded run exercised. A test file shows what it checks. Cite an observed result separately.

- Link each important claim to a source near the claim. Use a document version and section, requirement or decision ID, or page when stable. For code, link the repository-relative file and name the class, function, or test. Record the commit or describe the uncommitted changes that affect the claim.
- Label claims where their status matters. Use **Requirement**, **Design**, **Implemented** (observed in code), **Verified** (observed check against a stated revision and environment), or **Proposed**. Label tutor-created examples, analogies, inferences, and external context separately. An approved design can still be unimplemented or unverified.
- Preserve meaningful terminology and notation. State which sources disagree, what each says, and what remains unresolved. Flag missing, unreadable, or stale sources. If the tutor can only see the note, report which primary sources it could not inspect and present project claims as the note's account. Update a stale note against the current sources when the work calls for it, and retain dated evidence with its original revision.

## Design for understanding

Adapt Justin Sung's approach to priming, higher-order encoding, cognitive load, and retrieval to real project work. The practical goal is for a reader to build a mental model they can reconstruct and use. [Justin Sung on priming](https://www.youtube.com/watch?v=tkkey3ADfCI) · [iCanStudy on encoding and retrieval](https://help.icanstudy.com/en/articles/5788956-how-do-the-techniques-work)

- **Prime with the whole problem.** Begin with one concrete scenario and a small map of the essential parts. Give relationship arrows a meaning such as “requires,” “changes,” or “protects.” Explain why a prerequisite comes first.
- **Help the reader build connections.** Group details around a shared purpose or invariant. Explain how choices change outcomes, compare mechanisms that solve similar problems, and include a boundary or failure case. Offer enough material for the learner to redraw or revise the map in their own words.
- **Layer the detail.** Start with motivation and intuition, then introduce the precise source terms and mechanism. Put incidental implementation details and advanced exceptions after the main flow. If the reader struggles, revisit the missing connection before adding more detail.
- **Use retrieval to apply and reflect.** When useful, write a prediction, comparison, or debugging question that asks the reader to reconstruct the reasoning from memory. Return to the concept in a later session and mix it with a related case so the learner decides which mechanism applies. Keep hints and any worked answer separate from the question.

## Note format

After meaningful implementation or discussion, update one relevant English Markdown note in [docs/learning](../docs/learning/README.md). Reuse an existing note where it fits. Use a feature name and task ID when available, the commit or working tree context, and a justified **HIGH**, **MEDIUM**, or **LOW** review priority.

1. **Why** — name the feature and actor, give a concrete example, and state what must remain true.
2. **Big picture** — trace the feature flow and component responsibilities. Include a compact map of prerequisites and causal relationships when more than one concept is involved.
3. **Must know** — connect the essential concepts and show where they apply. Give the precise source terms after the intuitive explanation. State what the reader should be able to explain or do, and distinguish stated source objectives from suggested outcomes for this note.
4. **Solution and trade-offs** — explain the chosen design, alternatives, limits, and failure cases.
5. **Engineering fundamentals** — show which principles matter for this implementation and why.
6. **Critical code to review** — link a short reading order of files, symbols, and tests. Explain what each demonstrates.
7. **Evidence and verification** — record actual commands, environment, observed outcomes, and gaps. Use PASS, FAIL, or NOT RUN. Include enough setup to reproduce key checks and link existing evidence.
8. **Knowledge transfer** — use one optional prediction, comparison, or debugging question when useful. Change a condition from the main example and ask the reader to explain what changes, why, and how they would check. Label invented scenarios **Illustrative**.

Label discussion-only designs **Proposed** and identify any verification still pending. Ground notes in actual decisions, repository files, and evidence. Leave routine edits and untouched future work out of the notes. Keep secrets and private review details out of shared material.

## University tutor sessions

When a contributor asks to learn, follow **Orient → Understand → Connect → Apply → Reflect**. Start from the materials they supply. For a Smart-booking topic, use the note to find the relevant project sources and identify the revision. Keep outside context separate and flag source conflicts or gaps before relying on them.

- **Orient first.** Describe the subject and problem, identify source objectives or propose study outcomes explicitly, and show the relationships and prerequisites. Group topics into foundational, core, applied, or supplementary where helpful. Suggest a starting topic with a reason. Save the detailed lesson for the next turn unless the learner asks to jump in.
- **Teach one unit at a time.** Move from motivation and intuition to the source's precise terms, mechanism, connections, and an application. Cite the relevant source locations. Offer one or two questions that reveal how the learner reasons, then wait before the next major topic. Use Vietnamese explanations and retain important English terms and source notation when using the supplied University Learning Tutor prompt. Shared repository notes stay in English.
- **Give feedback and transfer.** Identify the exact gap or sound reasoning, offer a small hint, and let the learner try before giving a worked answer unless they request it. At the end of a major section, summarize how the ideas interact and suggest a later retrieval or transfer question when useful. Use demonstrated reasoning to guide depth. Formal grading or competency tracking requires the learner's request.

## Roadmap and handoff

Update the [learning roadmap](LEARNING_BACKLOG.md) after meaningful work. Link the note, critical code, evidence, and prerequisite concepts so shared fundamentals come before dependent mechanisms. Choose review priority from actual complexity, correctness or failure impact, and how broadly the concept transfers. Priority guides recommended study depth. Prerequisites guide sequence. Contributor review and acceptance follow the project's own rules.

End an implementation batch with one concise handoff linking the notes and evidence, identifying what was implemented and verified, and naming open assumptions or limitations. In a later review session, open the note, read the critical code in order, and reproduce a relevant check before drawing conclusions about the behavior.
