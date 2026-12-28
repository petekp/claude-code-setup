# Before and after

Each example shows what to leave out and why. Preserve the facts that
support the point and the conditions that limit it.

## When to cut a whole point

Suppose a clock appears beside an email scheduled for later. The help
page explains how to tell whether the message has gone out.

Before:

> A clock icon appears adjacent to messages with a scheduled delivery time.

In the release notes, omit the icon. If scheduling is new, write "You can
now schedule an email to send later." If only the icon changed, cut the
item.

In help:

> A clock next to your email means it hasn't been sent yet.

Pass 1 comes before Pass 3. Making the sentence plainer helps only after
you've decided where the information belongs.

## 1. Mannered metaphor in an engineering note

Before:

> The cache invalidation path is the load-bearing piece here, and it quietly
> does a lot of work: every write has to surface through it before readers
> see fresh state, which is the real reason the latency budget earns its
> keep.

After:

> Every write goes through cache invalidation before readers see fresh
> state. That is why the latency budget matters.

Pass 3, literal over figurative. "Load-bearing", "quietly", "does a lot of
work", "surface", "the real reason", and "earns its keep" were each replaced
by the thing they stood for, and most of them stood for nothing.

## 2. Negated contrast and a triplet in a product post

Before:

> This isn't about speed. It's about trust. Fast, reliable, and predictable,
> the new sync engine changes what teams can expect from a shared workspace.

Suppose the team also supplied a test log showing that all offline edits
arrived after the network came back.

After:

> In our test, the app synced every offline edit when we reconnected.

Passes 1 and 3. Without those results, drop the unsupported claims or ask
the writer for evidence. The adjectives alone tell us nothing about speed
or reliability.

## 3. Over-compressed update

Before:

> Auth migration done. Two days. Zero downtime. Users happy. Boring wins.

After:

> We finished the auth migration in two days with no downtime.

Overcorrection: the fragments dropped the connectives and turned an outcome
into a slogan. The draft gives no evidence for "Users happy", so the rewrite
leaves it out. "Boring wins" was a punchline, so it is gone.

## 4. Scaffolding and chat residue in a PR description

Before:

> ## Summary
>
> Let me walk through the changes. First, I've extracted the retry logic
> into a shared helper. This is important because it was duplicated in three
> places. Second, I updated the tests accordingly. Happy to make any changes!

After:

> Three callers now share the same retry logic.

Pass 1, announcement and residue. "Let me walk through", "First", "Second",
"This is important because", and the closing offer were removed. "Updated
the tests accordingly" leaves the reader guessing. Only describe coverage
you can verify.

## 5. A caption that pre-empts a worry

Suppose the page already lists completed uploads under "Saved files."
Here is the caption under Cancel upload.

> Always keeps the files already transferred. Never wipes the folder like
> the old cancel did.

After:

> (cut)

Pass 1. Omit the history of the bug. If people need to know which files
they'll keep before they cancel, keep that part. "Files already uploaded
will stay in the folder."

## 6. Hedge and reassure around a recommendation

Before:

> It's worth noting that, to be fair, both approaches have merit, and the
> truth probably lies somewhere in between. That said, I'd genuinely lean
> toward the queue-based design here.

Suppose the writer's test notes say events were lost during a deploy with
the cron job and queued successfully with the other design.

After:

> I'd choose the queue. During the test deployment, the cron job dropped
> incoming events. The queue kept them.

Pass 3, preserve certainty. The writer had a reason and a recommendation.
Keep the writer's preference and its reason. If the writer is unsure,
say what is unknown and keep the recommendation conditional.

## 7. Dense syntax in a design summary

Before:

> Because the scheduler owns both admission and eviction, and because those
> two decisions share a budget that neither can see the other consuming,
> starvation under load is not a bug in either half but an emergent property
> of the split; the fix, accordingly, is a single accounting point.

After:

> The scheduler makes two decisions, admission and eviction. They share one
> budget, but neither can see what the other has spent. Under load that
> causes starvation. The fix is one accounting point that both consult.

Pass 3, one idea per sentence, and Pass 2, paragraph breaks. The content is
unchanged. "Not a bug in either half but an emergent property" was a negated
contrast, and "accordingly" was a connective the sentence order already
supplied.
