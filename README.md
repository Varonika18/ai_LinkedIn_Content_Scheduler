# Weekly LinkedIn Content Scheduler

**Status:** Live and running

## What this actually does

Think of this as your personal content assistant. Every week, it takes a handful of topic ideas you've jotted down, turns them into properly written LinkedIn posts, and then posts them for you on the right days — all without you lifting a finger after the initial setup. You just drop topics into a spreadsheet whenever inspiration strikes, and the rest happens on its own.

There are two moving parts working together, each on its own schedule.

---

## Part 1 — Writing the posts (every Monday morning at 8:00)

Every Monday, the workflow wakes up and:

1. Looks through your spreadsheet for any topics you've added that haven't been turned into posts yet.
2. Hands each topic to Gemini, which writes a full LinkedIn post out of it.
3. Spreads those posts across the coming week — one for each weekday, Monday through Friday.
4. Saves the finished post, its scheduled date, and marks it as "scheduled" right back in your sheet.

So by Monday morning, your whole week of content is written and lined up.

## Part 2 — Publishing the posts (every weekday morning at 9:00)

Then, each weekday morning:

1. It checks the sheet for anything scheduled to go out that day.
2. Posts it straight to your LinkedIn.
3. Marks it as "posted" so it never gets published twice.

That's it — write once a week, post automatically every day.

---

## Your spreadsheet is the control panel

Everything revolves around a single Google Sheet, and it's important that it stays a single sheet/tab — all the reading and writing happens by matching row numbers, so splitting things across different sheets or tabs would break it.

### The columns it needs (spelled exactly like this)

| Column | Who fills it in | What it's for |
|---|---|---|
| `Topic` | You | Your idea — just a sentence or phrase is enough |
| `Content` | The workflow | The full post Gemini writes for you |
| `PostDate` | The workflow | Which weekday it's scheduled for |
| `Status` | The workflow | Tracks progress — blank → `scheduled` → `posted` |

### Adding new ideas

Whenever you think of something worth posting about, just add a new row and type it into the `Topic` column. Leave everything else blank — the workflow fills those in for you on its next Monday run. No need to touch anything else.

---

## What's been tested and confirmed working

- The Monday writing step has been run for real: it picked up topics from the sheet, had Gemini write posts for each, scheduled them across the week, and saved everything back correctly.
- The daily publishing step has also been tested live: it correctly posted the post that was due that day, and left the ones scheduled for later untouched — so the timing logic is solid.

## Built-in safety net

If Gemini happens to be temporarily overloaded, the workflow automatically retries a few times before giving up, so a brief hiccup won't cause a post to be missed.

## Worth considering next

Right now, if a run ever fails, you wouldn't automatically know about it. Adding a quick email or Slack alert for failures could be a nice next step, so you're not left wondering why a post didn't go out.