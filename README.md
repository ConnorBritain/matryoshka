# Matryoshka

A skill for Claude Code. It explains one concept as a set of nested dolls.

A matryoshka is a set of dolls, each one inside the next. This skill explains a concept the same way: the same idea at 8 levels, from a kindergartner to a master of the field. Each level holds the level before it and adds one new layer. You stop at the level you need.

Then it shows the concept from the seats of the 5 people closest to your work, so that you understand what each of them cares about before you talk to them.

## What you get

**Part 1: the ladder.** Eight levels. Each level adds one layer.

| # | Title | The layer it adds |
|---|---|---|
| 1 | Kindergartner | The picture |
| 2 | Middle schooler | Why |
| 3 | High schooler | How |
| 4 | Undergraduate | The method |
| 5 | Graduate | Practice |
| 6 | Specialist | Limits |
| 7 | Researcher | The edge |
| 8 | Master of the field | Judgment |

Each level but the last ends with the question it cannot answer. That question opens the next doll.

There is also a short ladder (levels 1, 3, 4, 6, 8) and a long ladder (10 levels).

**Part 2: the stakeholder ring.** A stakeholder is a person who gains or loses something when the concept is built, changed or used. The skill chooses the 5 that are closest to the concept in your situation. The set is not fixed: a new concept or a new team gives a new ring. Each card says what the person cares about, how the concept looks from their seat, and the questions they will ask.

A card gives questions, not answers. You form the answers. That is the point: an answer you formed holds up in a real talk, and an answer you read out does not.

## The rules that make it work

- **One new layer for each level.**
- **Simple, never false.** A level can leave things out. It cannot say something that a higher level must take back.
- **Each level starts cold.** The reader can open any level first. Its first paragraph sets the scene from zero and says again, in plain words, the few things it needs from the levels before it.
- **One picture from the first level to the last.** Level 1 chooses a picture from daily life. Each later level builds on it, and the last level goes back to it. The subject never jumps.
- **Level 1 is plain, not childish.** The titles say how deep a level goes. They do not say who you talk to. No toys and no baby talk.
- **Plain language at every level** (ASD-STE100 Simplified Technical English): short sentences, active voice, and each sentence names who does what to what. A higher level goes deeper. It does not get harder to read.
- **Each term has its meaning next to it** where it first appears, at every level.
- **Long enough to teach.** A level is 3 to 5 short paragraphs: one that sets the scene, then the new layer.
- **Real numbers come from your material.** A guess is marked as an assumption.
- **Stakeholders are chosen from evidence** (your notes, team pages, job postings), with the source and the date. Each ring says who it left out.

## Install

Copy the skill folder into your Claude Code skills folder:

```sh
git clone https://github.com/ConnorBritain/matryoshka.git
cp -R matryoshka/skills/matryoshka ~/.claude/skills/matryoshka
```

For one project only, copy it to `<project>/.claude/skills/matryoshka`.

Start a new Claude Code session. The skill is then in the list of skills.

## Use

Ask in plain words:

- "Matryoshka: how a vaccine works."
- "Explain database indexes at every level, from ELI5 to PhD."
- "Matryoshka this design doc. I present it to the security team and the finance team next week."
- `/matryoshka gradient descent, short ladder`

Give it your material when you have it (a file, a repo, your notes). Then it uses your numbers and your names from level 4 up.

## A short example

Concept: *why a database index makes a search fast.* The levels here are cut to a few sentences each. A real level is 3 to 5 short paragraphs, and each one sets the scene again.

1. **Kindergartner.** A big book has a list at the back. The list tells you the page for each word. You do not look at each page. You look at the list.
   *It cannot answer: why not always make a list?*
2. **Middle schooler.** The list saves time when you look for a word. But each time someone adds a page, someone must also fix the list. So a list costs work.
   *It cannot answer: how does a computer keep the list in order?*
3. **High schooler.** The computer keeps the list sorted, in a structure called a tree. In a sorted tree it can throw away a large part of the remaining entries at each step.
   *It cannot answer: what is the usual structure, and how fast is it?*

Levels 4 to 8 go on to the usual tree structure, the cost of each write, the cases where the database does not use the list, the open questions, and the judgment of when not to add one. Level 8 goes back to the book and its list.

## What is in this repo

```
skills/matryoshka/
  SKILL.md                    the skill: when to use it, the rules, the checks
  references/levels.md        the 8 levels: reader, words, the one layer each adds
  references/stakeholders.md  how to choose the five, and what a card holds
  references/output.md        a YAML structure, for when the result goes into a page or an app
```

It is one skill, not a bundle. The ladder and the ring are two parts of one method, and the ring uses the ladder's level 5 as its base. Two skills would need the same rules twice.

## Limits

- The model writes the levels. Check levels 6 to 8 against a source you trust before you repeat them to an expert.
- The choice of stakeholders is as good as the evidence you give. With no evidence, each card is an assumption and is marked as one.
