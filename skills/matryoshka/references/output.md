# Output as data

Use this structure when the result goes into a page, an app or a file. One file can hold many concepts.

```yaml
levels:                      # the ladder, once for the file
  - {name: Kindergartner, adds: The picture}
  - {name: Middle schooler, adds: Why}
  # ... one entry for each level, in order
sources: "What you read, with the date. Which statements are assumptions."
concepts:
  - id: short-slug
    title: The concept in a few words
    why: One or two sentences. Why this concept matters in the user's situation.
    picture: The one picture that goes from level 1 to the last level, in a few words.
    left_out: Who is not in the ring, so the user can swap one in.
    holds: {metric-key: verdict}   # optional: measured results that the text relies on, for the tool to check
    levels:                  # same length and order as the top `levels`
      - text: The explanation for level 1. Three to five short paragraphs; the first one sets the scene from zero. A blank line starts a new paragraph.
        next: The question that this level cannot answer.
      # the last level has no `next`
    stakeholders:            # five, closest first
      - role: Platform engineer
        cares: What they care about and how the concept looks from their seat.
        asks:
          - A question, as they would say it.
        see: [where-to-study-1, where-to-study-2]
        why: Optional. Why this person is in the ring, with the source or the word "assumption".
        fears: Optional. The failure that lands on them.
```

`role`, `cares`, `asks` and `see` are required. `why` and `fears` are optional: leave them out when space is short, and then say in `sources` which parts of the ring are assumptions. A card has no field for an answer.

Rules for a page that shows this data:

- Show one level at a time, with level 1 open. Let the reader open the next doll from the question at the end of the level.
- Keep the level number, the title and the "adds" word visible, so the reader knows where they are on the ladder.
- Show the stakeholder cards after the ladder.
- If a sentence states a result in words ("the model only ties the baseline"), list that result under `holds`. The tool must stop when the result changes.
- Numbers that come from measured results must be filled from those results by the tool, not typed into the text. Then the text cannot go out of date.
