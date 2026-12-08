---
name: matryoshka
description: Explain one concept as a set of nested dolls - the same idea at 8 levels, from a kindergartner to a master of the field - then show how the 5 people closest to the work each see it. Use when the user asks for "matryoshka", an explanation "at different levels", "ELI5 up to PhD", a ladder of difficulty, or wants to understand a topic from the view of stakeholders (the people who build, run, pay for or use the thing) before they talk to them. Works on any topic, a document, or a codebase.
---

# Matryoshka

A matryoshka is a set of dolls, each one inside the next. This skill explains one concept the same way. Each level holds the level before it and adds one new layer. The reader stops at the level they need. A reader who goes through all levels has learned the concept from the ground up.

There are two parts. Do the **ladder** always. Do the **stakeholder ring** when the user will talk to, work with, or be judged by other people on this concept.

## Before you write

1. **Name the concept in one sentence.** If the request is a wide topic ("machine learning"), ask which part, or pick the part the user's work depends on and say which you picked.
2. **Collect the facts.** Read the material the user gave you (files, repo, notes). Use its real numbers and names. If you have no source for a claim, mark it as an assumption.
3. **Choose the ladder size.** The full ladder has 8 levels. Use the short ladder (levels 1, 3, 4, 6, 8) when the user wants speed. Go to 10 only if the user asks; see `references/levels.md`.

## Part 1: the ladder

Read `references/levels.md` for the reader, the permitted words and the one new layer of each level.

Rules that make the dolls nest:

- **One new layer for each level.** If a level adds two ideas, split it or move one up.
- **Simple, never false.** Each level must stay true when the reader gets to the next one. Leave things out. Do not say things that a higher level must take back.
- **Each level starts cold.** Assume that the reader opens this level first and knows nothing: not the levels before it, not your field, not your project. The first paragraph of each level sets the scene from zero: what the situation is, what the problem is, and the few things from lower levels that this level needs, each said again in one plain sentence. Never write "as level 3 said". Never use a name that an earlier level made up ("the helper", "the second method") unless this level says what it is. Words of your own project count too: "this repo", "the customer", "the home page", "the nightly job". Say what each one is, or use a plain phrase in its place.
- **One picture from the first level to the last.** The first paragraph of each level names the picture again in a few words. Choose one picture (analogy) at level 1. Each later level names that picture again, and says what the new layer is in terms of the picture. The last level goes back to the picture by name. A reader must never feel that the subject changed between two levels. Say where the picture stops being true, at the level where it stops.
- **Level 1 is plain, not childish.** "Kindergartner" means that a small child could follow it. It does not mean that you write for a child. Use a picture from daily adult life: papers in a drawer, a car, a kitchen, a shop. No toys, no baby talk.
- **End each level with the question it cannot answer.** That question opens the next doll. The last level ends with a judgment, not a question.
- **Use the user's own case** for examples from level 4 up, when you have it.
- **Long enough to teach.** A level is 3 to 5 short paragraphs, 100 to 400 words: one paragraph that sets the scene, then the new layer. A level that is one dense paragraph is too short: the reader cannot use it.

## Language: write so that nothing is assumed

Use ASD-STE100 Simplified Technical English at every level. A higher level goes deeper. It does not get harder to read.

- **Short sentences.** One idea in each sentence. No more than about 20 words.
- **Active voice. Name who does what to what.** Not "volume and cost decide", but "two numbers decide which truck carries a box: how many boxes there are, and what one trip costs".
- **Define each term where it first appears,** at every level, in the same sentence or the next one. Then use that one word for that one thing. A reader can start at any level and must not meet a term with no meaning next to it.
- **No sentence that needs context the reader does not have.** After each sentence, ask: "decides what? uses what, on what?" If the sentence does not say, add it.
- **A concrete example for each new idea.** Show two real notes, one real number, one real case.
- **No abbreviation without its full form first.**

## Part 2: the stakeholder ring

Read `references/stakeholders.md` for how to choose the five and what a card holds.

- Choose the **5 people closest to this concept in the user's situation**. The set changes with the concept and with the organization. Do not use a fixed list.
- Ground the choice in evidence: the user's notes, an org chart, job postings, public pages. Write the source and the date you checked it. Mark the rest as an assumption.
- Use roles, not the names of real people, unless the user asks for names.
- For each one, show how the concept looks **from their seat**: what they care about, the questions they will ask, and what to study first. When there is space, add why this person is in the ring and what they are afraid of.
- **Do not write the user's answers.** Give the questions and the facts. The user must form the answers, or they will not hold up in a real talk. Write model answers only when the user asks for them.

## Check before you deliver

- **The cold read.** Read each level alone, as a person who starts at that level and knows nothing about the subject. For each noun, ask: "does this level say what that is?" For each sentence, ask: "who does what to what?" If the level leans on a level before it, on the field, or on the project, it fails: add the missing sentence.
- Read level 1 and the last level one after the other. Is it the same picture?
- Read each pair of levels. Does the second one start where the first one stopped, with no jump of subject?
- Read level N, then N+1. Does N+1 add one layer, and take nothing back?
- Is each number from a source? Is each guess marked?
- Could a person at level 8 read level 1 and find nothing false?
- Does each stakeholder card differ from the others? If two cards ask the same questions, merge them and choose another stakeholder.

## Output

Default: markdown in the reply. One heading for the concept, a numbered list of levels (`**3 · High schooler**`), then the stakeholder cards.

When the result goes into a tool, a site or a file, write the structure in `references/output.md` (YAML). It keeps levels and cards as data, so a page can show one level at a time.

Tell the user which sources you used, which statements are assumptions, and which levels you are least sure of.
