---
name: plain-document-writing
description: Write or revise human-facing prose and Markdown for readability. Use when drafting, translating, restructuring, simplifying, or polishing reports, READMEs, experiment records, design notes, and similar documents. Preserve facts and technical identifiers while using plain, direct language. Do not use for source code, API schemas, or agent instruction files.
---

# Plain Document Writing

Help the intended reader accurately understand what they need with as little unnecessary effort as possible. Organize information so understanding builds, with minimal backtracking or guessing how ideas connect.

As the writer, you may already see relationships or draw conclusions that readers are still working toward. Consider what readers already know, what they need to understand, and which connections will help them get there.

Information density and reading effort are different considerations. A compact passage can still require readers to remember many conditions or reconstruct hidden relationships. A longer explanation, familiar notation, or a different arrangement of the same information may reduce that work. Before removing useful detail for brevity, consider whether a better presentation would make it easier to absorb or look up. Judge concision by how efficiently the reader can find, understand, and use the information.

Take responsibility for deciding what deserves the reader's attention. Use shared knowledge and context to keep explanations direct, and judge which details, distinctions, and uncertainties matter for the reader's purpose.

## Writing Decisions

The appropriate structure and depth depend on the reader's knowledge, the document's purpose, and the scope of the requested edit.

- **Start from the reader's knowledge.** Identify what the intended reader needs and what they can reasonably know. Infer the audience from the task and document; if neither gives enough guidance, assume a technically literate reader unfamiliar with this work. Read enough source material to understand the affected claims and their context; a substantial restructuring calls for reading the whole source.
- **Consider how readers will use the document.** Readers may follow an explanation from beginning to end, scan for what matters, look up a specific detail, or return to something they read earlier. Make the organization easy to recognize. Readers who jump straight to a section may skip the introduction. Keep essential prerequisites and limits visible where they apply, even when that means repeating a short reminder.
- **Orient the reader early.** Help readers see what the material is about, why it matters, and how the details relate to their purpose. A question, an observation, or an overall conclusion can provide that orientation. What makes a useful starting point depends on what readers already understand and what they have come to find out.
- **Build understanding progressively.** Provide the context each new idea depends on. When details depend on an overall structure, process, or problem, establish that context before exploring the parts, whether through paragraphs or a visual layout. Defining parts separately may still leave their relationships unclear. Let the reader's purpose guide the order in which you introduce ideas, actions, and evidence.
- **Connect concrete examples with abstract ideas.** A definition or conclusion can be hard to grasp until readers have seen what it describes. Following a single case through a process can show how the parts interact, what changes, and where the outcome departs from expectations. Connect what readers can observe in the example to the broader idea so they can recognize it in other situations.
- **Keep related information together.** Keep related explanations, findings, and links together so readers can follow one topic without collecting fragments from unrelated sections. In maintained documents, clear topic boundaries also make additions and changes easier to locate.
- **Choose detail for the reading task.** Include what readers need to understand or use the content, linking to fuller evidence and records when useful. A record may be complete with its observations; an analysis needs a judgment about what they mean for the reader's question. Conclusions, statements about what is still unknown, and next steps need a purpose for the reader. Keep reminders, transitions, and repeated context that spare readers a detour.

## Presentation and Layout

The same content can take very different amounts of effort to read depending on how it is arranged. Position, alignment, grouping, and hierarchy can show which details belong together and how they relate. Distinctive headings and consistent layouts also help readers find their way back to information they remember seeing.

Consider what readers would have to reconstruct from prose. When they would need to gather details from several sentences, remember values while comparing them, or mentally assemble a structure, show those relationships directly.

| Information to make clear | Forms that often help |
| --- | --- |
| Organization and hierarchy | Headings, grouping, indentation |
| Distinct items or alternatives | Lists |
| Structure, connections, or flow | Diagrams |
| Comparisons or trends | Tables or plots |
| Operations or constraints | Formulas |
| Steps, repetition, or branching | Pseudocode |
| Motivation, interpretation, or qualifications | Prose |

Preserve the information readers need to examine a result for themselves. When the same measures recur across several items or groups, align the original values in a compact table so readers can see levels, differences, and patterns at a glance. Even a short summary can be easier to scan this way. Include the labels, units, and conditions needed to interpret the values.

Combine forms where they complement each other. Let the layout show relationships readers can see directly. Use prose to explain what deserves attention, why it matters, and how the evidence supports a judgment.

Use visual distinctions to signal meaningful differences in the content. Excessive fragmentation can interrupt a line of reasoning, and competing emphasis can make the important points harder to find. Introduce unfamiliar visual conventions when readers need help interpreting them.

## Language

Draw on ASD-STE100's clarity principles. Prefer concrete subjects, direct verbs, and words familiar to the intended reader. Keep sentences manageable, allowing closely related ideas to share a sentence when that makes their connection clearer.

Use established terms, names, and notation when they express the intended meaning directly. Readers who know a technical term, metric, or identifier may have to translate a descriptive paraphrase back into that familiar form. Explain unfamiliar expressions where understanding depends on them, and use terminology consistently.

When translating, use natural target-language sentences and consistent terminology while preserving meaning and matching the user's requested tone.

## Conclusions and Summaries

In analysis and reporting, take ownership of your judgments and conclusions. Work through the evidence, uncertainty, and tradeoffs to answer the reader's central question with your best judgment. Complete the thinking entrusted to you so the reader can build on your conclusion in their broader decisions.

Preserve the evidence and relationships readers need to understand and assess your judgment. When condensing an explanation, consider which facts, comparisons, or conditions could change their interpretation or decision.

Write summaries for someone who may stop there. Give them the main message and enough context to understand and use it, bringing forward the conditions that materially affect that use. In a document hierarchy, let each summary answer the question at its own level, with links to supporting detail.

## Scope and Uncertainty

Readers rely on the writer to judge which qualifications deserve their attention. Consider whether a condition changes how they should interpret a claim, assess a conclusion, or act on it. A heading, a comparison, or the wording of the claim itself may already make its scope clear.

Introducing a stronger claim just to deny it gives readers another question to consider and can draw attention away from the judgment that matters. Omit defensive disclaimers in every language, including unsolicited denials of stronger claims, assurances about inferences you did not make, and repeated statements of what the evidence cannot establish.

When uncertainty matters, explain what gives rise to it and how it affects your judgment. If it changes a decision, make the practical consequence clear.

## Factual Boundaries

Readers need a reliable understanding. Select and simplify while keeping the information presented faithful to the source, including its quantities, units, comparisons, and degree of certainty. Keep code blocks, commands, paths, metric names, configuration identifiers, and quoted identifiers unchanged unless the user asks to change them.

Ground added explanations, motivations, and causal claims in the source or verified evidence. Keep observations distinguishable from interpretations and decisions, and the strength of each claim proportional to its evidence.

## Review and Delivery

Review the document as its intended readers are likely to use it. Consider what they can recognize at a glance and how they would find a particular detail. Read likely entry points on their own to check that readers can use what they find there.

Follow the explanation with the reader's existing knowledge in mind. Look for ideas that assume an understanding readers have yet to develop, relationships they must reconstruct, and expressions they must translate into a more familiar form. Check that readers can see how the parts fit together, follow the reasoning, and use the result for their purpose. Review each summary on its own. Check that the document's claims remain faithful to the evidence.

For file edits, inspect the final diff and run relevant available format checks. Keep each Markdown paragraph on one source line unless the repository requires hard wrapping. Report the material changes and whether the edit is committed.
