---
name: release-notes
description: Write or edit release notes and changelog entries for existing users. Choose what they'll notice after updating and explain anything they need to do.
---

# Release notes

Decide what's worth saying before deciding how to say it.

## Choose what belongs

Read the changes since the previous release. For an older release, compare its tag with the one before it. Use the PRs, issues and diffs to check what users experienced and what changed.

Before drafting, picture someone using the product. What can they do now? Which annoyance went away? What do they need to know before they update?

- Start with the changes that answer those questions. Several commits can fix one problem. Describe it once.
- For each remaining detail, ask what someone would miss if you left it out. A change can be visible in every app and still be too minor to mention.
- Leave out work that only affected unreleased builds. If you can't establish a benefit, don't invent one to justify a bullet.
- Keep required actions, breaking changes and security fixes even when they affect few people. Check the release guide, README and previous update instructions for each app.

## Write for someone who uses the product

Lead with what matters most to someone deciding whether to update. Weigh how often the problem occurs and what it costs the person. A small release may need just one sentence. Never pad a list or repeat the headline to fill a section.

- For a fix, name the problem the reader would recognize and when it happened. "On iPhone, the keyboard used to cover Send. Now the button scrolls into view when you tap Reply."
- Use familiar names. Write "your reply" for "the words you sent." Quote button labels, tabs and messages exactly.
- Match the emphasis to the consequences. A convenience can take one line. Save warnings for risks people can act on, such as losing work during an upgrade.
- Keep the facts that limit a claim. If a fix only works on one platform, name it. Link the issue or PR when it helps, and credit the person who reported the problem.

## Arrange what remains

Put any step people must take before updating at the top. Say what to do if a feature they rely on has changed or gone away.

- Group related changes by app when it helps readers find their own. Skip empty headings. Reuse a before-and-after image from the PR when it shows the difference better than words.
- Give performance improvements their own section. Name the action that got faster or used less memory. Give a measured before and after with the test conditions, or link to the comparison. Distinguish a simulator or benchmark from what users experienced.
- Give security fixes a separate, visible section. Explain who was affected, what changed and what readers should do. Link the advisory when available.
- Keep update steps easy to find. Preserve working commands from the previous release unless the steps changed. Put a step specific to one change with that change. Long per-app commands and troubleshooting can go in expandable sections.
- Include technical details only when they help someone use or maintain the product. Use a closed `<details>` section titled "Under the hood" for those details. Keep required compatibility changes visible.

If nothing changes for users, say so briefly and give any relevant update or security information.

## Example

Suppose a release saves unfinished replies, adds an arrow beside sent replies and requires people to reconnect their calendar. The arrow explains itself. Reconnecting the calendar matters even to someone who skips the rest.

```markdown
**After updating, reconnect your calendar in Settings to keep getting reminders.**

- Unfinished replies are now saved.
```

## Check

Read each item without the commit list. Cut any line whose only purpose is to document that work happened.

Before publishing, give only the notes to a reader with no other context. Ask what they will notice after updating and whether they must do anything. Rewrite when either answer is wrong. When you have no way to hand the notes to a separate reader, skip this step and say so in your handoff.

## Publishing

Follow the project's release doc for when and how to publish. Writing the notes does not authorize publishing them. Publish with `gh release create <tag> --notes-file <file>` or `gh release edit <tag> --notes-file <file>`, then re-read the published body with `gh release view <tag> --json body`.
