---
name: refine-prose
description: >-
  Choose what a reader needs before drafting or editing. Cut whole points
  that add nothing, lead with what matters, and use the reader's words.
  Preserve the writer's meaning and voice. Use when drafting, revising,
  tightening, editing, proofreading, or reviewing prose, including
  essays, posts, emails, PR descriptions, docs, plans, reports, comments,
  commit messages and UI strings. Also use for requests like "clean
  this up", "make it read better", "tighten this", "does this sound like
  AI", "de-slop", or "humanize". Not for code.
---

# Refine prose

Decide what's worth saying before deciding how to say it.

## Before you start

Identify the reader and what they need. A teammate deciding whether
to merge a change needs different details from someone learning to use it.

Respect the scope of the edit. In a draft, choose the points before writing.
In a rewrite, reconsider what's there. For proofreading, preserve the content.
In a review, report what to change and leave the text alone.

For Pete's messages and posts, apply `~/.claude/skills/write-as-pete/VOICE.md`
after the passes below. For interface strings, use
`~/.claude/skills/clean-copy/SKILL.md` to decide what stays on screen and how
to report a batch.

Ask only when the answer would change the edit materially. Otherwise choose
the reading a careful editor would choose and say so in one line.

## Pass 1: Choose what belongs

Ask what this reader would miss if you left a point out. Would they
misunderstand something, make a different decision or lose a step they need?
In a story or a personal note, would they lose a sense of the writer or
what happened?

Start with the points that answer those questions. A fact can be accurate,
specific and easy to read, yet still be beside the point. Cut it. Don't
invent a benefit or a risk to make it sound important.

Suppose support checked the logs after an upload timed out and confirmed
the file arrived. Tell the sender, "Your file arrived. You don't need to
upload it again." In an incident report, explain how the logs confirmed it.

Keep what the reader needs even if they wouldn't know to ask. Preserve
required steps, risks, evidence and the conditions that make a claim true.
Keep details the user explicitly requested. If they asked for a complete
record, make the important parts easy to find in it.

Now check each section, paragraph and sentence.

- Cut repetition, including captions that repeat labels and summaries that
  repeat a short argument.
- Drop reassurances about problems the reader has no reason to expect.
  Mention a past failure when it helps someone recognize a fix or act safely.
- Delete announcements like "In this section we will" and "It's worth
  noting that." Start with the point.
- Cut a slogan, closing moral or decorative metaphor if it adds nothing.
  When it contains a useful thought, state that thought directly.

Remove any empty heading, caption or transition left by a cut. Preserve
examples, observations and judgments that give the piece its point or its
voice. If a claim needs support the writer hasn't supplied, flag the gap.
Never make up the missing evidence.

## Pass 2: Put it in the reader's order

- Lead with the conclusion, the decision, the verdict, or the thing that
  happened. Reasons follow. The reader can stop when they have enough.
- One move per paragraph. A paragraph that does two things gets split. A
  paragraph that does nothing the previous one did not gets merged or cut.
- Keep the connectives the reasoning needs: because, so, but, unless, which
  means. Cutting them to sound crisp leaves the reader to rebuild the
  argument.
- Structure follows the content. Lists for parallel items or steps. Headers
  only when a reader will jump between sections. Bold for the one thing a
  scanning reader must not miss. A table for a comparison. Prose for
  reasoning.
- Length follows the thought. Keep text short by leaving out what would not
  change what the reader does next, not by compressing what remains into
  fragments, abbreviations, or arrow chains. A reply can be one line. An
  argument needs its paragraphs. Do not pad a short answer to look
  considered.
- When summarizing a source, reword it in your own indirect speech and mark
  the few exact phrases you keep as quotations.

## Pass 3: Make each sentence state something

- **One idea per sentence.** About twenty words is a working ceiling for
  dense material. A reader holding a lot should not also hold a subordinate
  clause. Split at the clause instead of joining clauses with a semicolon or
  a colon.
- **A named subject doing a concrete verb.** Passive voice is fine when the
  actor is unknown or beside the point. It is a problem when it hides who
  decided. An abstraction doing a human thing hides the person the same way:
  the data does not tell, the decision does not emerge, the bottleneck does
  not move. Someone read, decided, or changed something. Name them, or use
  "you" or "we".
- **Literal over figurative.** Mannered prose substitutes metaphor and
  flourish for direct statement: "a dial worth turning" for "a parameter
  worth varying", "earns its keep" for "still matters", "load-bearing" for
  "necessary". The phrase displays the writer and costs the reader, and the
  metaphor drags in connotations nobody chose. When a literal phrase is
  available, use it. Keep a figure only when it explains something the
  literal phrase cannot, and use it once. A figure repeated through a
  section as its connective tissue has stopped explaining.
- Use the reader's name for the thing. Write "your reply" for "the words
  you sent." Keep the name consistent. Avoid invented labels and strings
  of hyphenated words. Define an unfamiliar term once if the reader needs it.
- **Describe what is present.** "It's not X, it's Y", "not just X but Y",
  "less like X and more like Y", "rather than merely X", and a list of what
  something is not all assert by ruling out a claim the reader never made.
  State Y. Keep the contrast only when the reader actually holds X.
- **Specific over categorical.** "The reasons are structural" names nothing.
  Say the reason. "Every", "always", "never", and "nobody" claim more than
  the writer knows. Use the real scope.
- **Preserve distinctions and certainty.** Current state versus history. Raw
  input versus validated data. What was tried versus what is inferred. Keep
  a hedge attached to the claim that is uncertain and remove hedges from
  claims that are not. Do not flatten a strong judgment into a balanced one,
  and do not promote a guess to a fact.
- **No sincerity or emphasis modifiers.** "Genuinely", "honestly", "frankly",
  "truly", "actually", "honest take", "to be clear", "full stop". They assert
  weight instead of carrying it. Delete them and let the sentence stand.
- **Keep the technical term** when it names the thing precisely. Explain it
  once if the reader may not know it. Do not swap it for a vaguer word to
  sound plain.

## Pass 4: Remove the patterns that mark machine writing

Read [references/patterns.md](references/patterns.md). It lists the
constructions current models overproduce, grouped by level, each with why
it reads as machine-made, the fix, and how current the evidence is. Apply it
with judgment. A pattern is a signal, not a violation: a list of three that
really has three items stays, and an adverb that changes the meaning stays.

Before finishing, read
[references/overcorrection.md](references/overcorrection.md). Editing
against these patterns produces its own tells: clipped fragments, missing
connectives, uniform paragraph length, and a flat register that sounds like
nobody.

## Pass 5: Voice

Plain is not the same as generic. A specific noun, a real number, and a
stated opinion keep plain prose from sounding like nobody.

**Default register** for agent deliverables: docs, plans, reports, reviews,
PR descriptions, comments, commit messages, replies to Pete.

- Short sentences, one idea each, conclusion first. Pete reads this way.
- Simple, precise words. Name what a thing is or does in its domain, and
  use one name per concept throughout.
- No em dashes, parentheticals, or arrows. Each em dash becomes the
  punctuation it stood in for: a period, a comma, or a colon.
- Numbers, paths, and identifiers go in a table, a code span, or a line of
  their own, not inside a sentence.
- Headers only above about five hundred words, and at most three.

**Pete's own voice.** Run the passes above first, then apply the voice guide.
Preserve the strength of his reaction, his qualifications where they sit,
and the length the thought needs. Do not add slang, a coined term, a joke, or
a punchy ending to sound like him.

**A piece the user will publish under their name.** Their voice, not the
default register. Keep their stance, their examples, and their asides, and
change only what fails a pass above. If a passage needs an example or judgment
the writer hasn't supplied, mark where it belongs.

**Someone else's draft.** Keep the choices that carry their meaning or
personality, including an aside or an exclamation. Change only what fails a
pass above, and say what you changed.

**Interface strings.** The survival rules in `clean-copy` govern what stays
on screen. Read each string next to the label, value, and button around it.

## Delivering

- **Rewrite.** Lead with the revised text in copyable form. After it, and
  not before, list the substantive cuts (content removed, not phrasing) and
  any ambiguity you resolved by assumption. Do not narrate phrasing changes.
- **Review.** Report each finding as location, current text, the rewrite or
  `cut`, and the reason in a few words. Do not report or rewrite text that
  passes.

Never add facts, claims, examples, or feelings the source did not contain.
If a required fact is missing, mark the gap. Refining a draft does not
authorize sending or posting it.

[references/examples.md](references/examples.md) has before-and-after
passages with the pass that fired on each change.
[references/SOURCES.md](references/SOURCES.md) records the research behind
the pattern list and why items from earlier lists were dropped. Read it when
maintaining the skill, not when using it.
