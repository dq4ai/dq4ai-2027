# Content guide

You only need to edit files in `src/content/`, and you can do it in the GitHub web interface: open
the file, click the pencil, change it, and commit. In the commit message, say where the fact came
from. The site rebuilds itself in about two minutes, so open the page afterward and check it: the
build catches invalid content, but not a valid date that is wrong.

Prefer not to edit files?
[Open a content update request](https://github.com/dq4ai/dq4ai-2027/issues/new?template=content-update.yml)
instead.

If something is wrong the build stops, the live site stays as it was, and the failed run under the
**Actions** tab names the file and field to fix, for example:

```text
dates.yaml → notification.date: Author notification (December 1st, 2026, 23:59 AoE) must be after
Paper submission (December 11th, 2026, 23:59 AoE)
```

Write `TBA` for anything not known yet. The site shows "To be announced" (or "Not recorded" for a past edition), and each build lists what
is left. Keep the quotes around dates, and keep the indentation as it is.

## Common edits

| To change                               | Edit                                  |
| --------------------------------------- | ------------------------------------- |
| Deadlines                               | `dates.yaml`                          |
| Workshop date, contact, submission link | `site.yaml`                           |
| Template, review model                  | `site.yaml`                           |
| Paper lengths, topics and their bullets | `cfp.yaml` (`paperLengths`, `topics`) |
| Formatting, anonymization               | `submission.yaml`                     |
| People and committees                   | `people.yaml` and `committees.yaml`   |
| Keynotes                                | `keynotes.yaml`                       |
| Program                                 | `sessions.yaml` and `talks.yaml`      |
| Accepted papers                         | `papers.yaml`                         |
| Announcements                           | a new file in `news/`                 |

## Say when details will be known

If you know roughly when the missing details will be announced, add one sentence to `site.yaml`. It
appears under the banner at the top of the page. Leave it out if you do not know.

```yaml
statusNote: Your sentence here.
```

## Set the submission link

Submission ends on the previous edition's sentence: "Authors must format their submissions according
to the CEUR-WS proceedings template, and all submissions in PDF format should be submitted here."
Until `submissionUrl` in `site.yaml` is set, "here" is a placeholder that looks like a link and goes
nowhere. Set `submissionUrl` to the real address and "here" becomes that link.

## Link the paper template

`paperTemplate` in `site.yaml` is the template's name, and `paperTemplateUrl` is where to get it.
Once both are set, the name becomes a link.

`submissionLinks` is an optional list of further links, such as guidelines and templates, each with a
`label` and a `url`. They are listed under the submission sentence.

## Set or extend a deadline

Deadlines end at 23:59 Anywhere on Earth, which is written with `-12:00`:

```yaml
- id: submission
  label: Paper submission
  kind: submission
  date: "2026-12-11T23:59:00-12:00"
```

To extend it, keep `date` and add one line. The old date appears struck through.

```yaml
extendedTo: "2026-12-18T23:59:00-12:00"
```

This updates the Important dates section, `cfp.txt` and the calendar file. Also post a news item.

## Add a program committee member

Add the person once to `people.yaml`:

```yaml
- id: jane-doe
  name: Jane Doe
  affiliation: Example University
  country: France
```

Then add `jane-doe` to `members` under `program-committee` in `committees.yaml`. The list sorts
itself alphabetically by name as written, first name first (`order: name`). To sort a committee by
surname instead, set `order: surname`; if a surname is not the last word of the name, add
`surname: van der Berg`.
Optional links: `url`, `orcid`, `dblp` (full addresses).

A committee's optional `note:` (for example `note: To be completed.`) shows after its names. Delete
the line when it no longer applies.

## Publish the program

The Program section and its menu link stay off the page until the first session is added, as the
organizers asked.

First set `workshopDate` in `site.yaml`. Then add sessions, with the venue's time offset (`+02:00`
in Lille in April). Sessions must fall on the workshop date and must not overlap.

```yaml
# sessions.yaml
- id: session-1
  title: Data quality for LLMs
  kind: talks # or keynote, break, other
  start: "2027-04-06T09:00:00+02:00"
  end: "2027-04-06T10:30:00+02:00"
  room: TBA
  chair: jane-doe # optional, an id from people.yaml
```

```yaml
# talks.yaml, in speaking order
- id: talk-1
  session: session-1
  title: An example talk
  speakers: [jane-doe]
  paper: paper-1 # optional, an id from papers.yaml
```

## Add accepted papers

As on the previous edition's site, accepted papers appear in the Program, through the talk that
presents each one (`paper` in `talks.yaml`). `type` is `research`, `system` or `vision`.

```yaml
- id: paper-1
  title: An example paper
  authors: [Jane Doe, John Roe]
  type: research
  url: https://example.org/paper.pdf # optional
```

## Add a keynote photo or sponsor logo

Put the image in `src/content/images/`, then refer to it with a description for people who cannot
see it. Check that you may publish the image first.

```yaml
photo: { file: jane-doe.jpg, alt: Portrait of Jane Doe }
```

## Post news

The three latest news items show in the News box at the top of the page, after "We are delighted to
announce:", so write each as what is announced. Put people's names in `**bold**`: they show in red. Write a link to another site as
`<a href="https://..." rel="noopener">text</a>`; a test fails a link without `rel="noopener"`.
Every item also goes to the RSS feed (`rss.xml`). Items of the same day show in the order of their
file names. The text below the `---` is what the box shows; `summary` is for the feed. Add a file
such as `news/2026-12-01-deadline-extended.md`:

```markdown
---
title: Submission deadline extended
date: "2026-12-01"
summary: The paper submission deadline is now 18 December.
---

The paper submission deadline is extended to December 18th, 2026.
```

## Harmless build messages

`The collection "papers" does not exist or is empty` only means that list has nothing in it yet.
