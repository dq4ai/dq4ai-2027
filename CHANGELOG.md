# Changelog

## Unreleased

Page limits exclude references: full papers up to 8 pages, short papers up to 4. Submission lists
CEUR-WS's publication guidelines, its paper templates and the Overleaf template (`submissionLinks`
in `site.yaml`).

Submissions use the CEUR-WS proceedings template (1-column template), which now links to its Overleaf
page.

The Honorary Chair is back under Organization, before the Workshop Chairs, in the keynote speakers'
type: as its own section it had no menu link.

Katja Hose's keynote entry reads "TU Wien, Austria".

The News box names both keynote speakers on one line: "Ziawasch Abedjan (TU Berlin) & Katja Hose (TU
Wien)".

The Honorary Chair has its own section, just before the keynote speakers, and is no longer under
Organization. The deadline news reads "You can submit your papers through this portal", without
"23:59 AoE".

Katja Hose (TU Wien) gives a keynote; her talk details are TBA. The News box lists both keynote
speakers under "DQ4AI keynote talks will be given by:", and its affiliations are short, without
countries: AT&T Chief Data Office, TU Berlin, TU Wien.

The News box text is bold, with "Honorary Chair" and "keynote talk" in italic.

The Submission section says submissions "should be submitted through EasyChair", linked. Not "here":
a link must say where it goes.

The paper deadline news links to the EasyChair submission page. Robert Wrembel (Poznan University of
Technology, Poland) joins the Program Committee.

The News box says "We are delighted to announce:" once, above its items, with no "New" on each.
People's names in it are red.

A small News box opens the page, as on ICDE 2027's site: the three latest items, recent ones marked
"New". It announces the Honorary Chair, the keynote speaker and the paper deadline. Its title is red
and its badges green.

Ziawasch Abedjan's keynote is "Ad-hoc Data Integration in Data Lakes", with its abstract.

The organizers' tenth round. Every date reads in English style, month first with an ordinal day:
"January 8th, 2027, 23:59 AoE", "April 6th–9th, 2027". The paper lengths no longer say "systems"
twice: short papers describe "work in progress, demos/systems/applications, or vision/innovative
ideas". Farah Benamara's affiliation is now IRIT, University of Toulouse.
Dario Satriani (Eurecom, France) joins the Program Committee.

The organizers' eleventh round. The menu says "Organization", and the section has no title on the
page: it opens directly on the Honorary Chair and Workshop Chairs. Laure Berti-Equille (IRD, France)
joins the Program Committee.

The organizers' twelfth round. The Honorary Chair title is blue and the size of the "Keynote
Speakers" title. Jesualdo Tomás Fernández Breis now reads Jesualdo Fernández Breis. The Program
Committee no longer ends on "To be completed.".

The organizers' ninth round. About is justified, every full line ending at the same column. The
dates no longer end on "All deadlines are Anywhere on Earth (AoE, UTC−12)."; each date still says
AoE. The Honorary Chair, Workshop Chairs and organizers now sit under a "Workshop Chairs" title,
which is in the menu. The Honorary Chair reads in the keynote speakers' size.

Author notification is due 15 February 2027 and camera-ready papers 28 February 2027 (were
20 February and 5 March). The topics open on "Topics of interest include, but are not limited
to:", and the paper categories have no "Paper categories" title.

The organizers' eighth round. About speaks of generative AI instead of LLMs. Topics are four
groups: data and knowledge quality management, data quality across the AI lifecycle, AI-driven
quality management, and evaluation, benchmarks, and applications.

The header and footer read "DQ4AI", without the year. The banner photo's credit is back, out of
sight until the photo is hovered, focused or tapped, as its CC BY-SA licence requires.

Paper submission is due 8 January 2027, 23:59 AoE, a week earlier than before (was 15 January).

The organizers' seventh round. The banner has no logo, and a brighter photo: the Grand'Place by
day (Velvet, CC BY-SA 3.0), under a lighter veil that keeps white text above 4.5:1. Program
Committee members missing a country now show one (Italy, USA, China, Germany). The page ends on a
"Past Edition" section, not in the menu, that thanks Prof. Sven Groppe and links to the QuaLLM-KG
workshop; `/previous-editions/` leads there.

The Organizers section shows no "Organizers" title, as the organizers asked: the Honorary Chair and
Workshop Chairs titles open it. The menu has no Organizers link either. The title stays for screen
readers (`hideTitle` and `notInMenu` in `src/lib/nav.ts`).

The organizers' sixth round. About reads as the organizers rewrote it. Topics: "Quality in LLMs and
generative AI" drops "NLP" from its title, "AI for data quality" has four new bullets (AI-driven
profiling, evaluation and monitoring; automated error detection and repair; LLM-based integration
and transformation; AI agents for data quality management), and "Technology transfer" leaves
Applications. Submission opens the categories with "The workshop solicits papers in the following
categories:" and closes them with one sentence on lengths (full papers up to 8 pages, short papers
up to 4, including references), in place of a page limit in each category (`pageLimit` becomes
`paperLengths` in `cfp.yaml`). The dates table has no status column, and the AoE note no longer
explains when a day ends. The contact is the page's last line. No paragraph or bullet ends on a
word alone. Sijie Dong's affiliation is Ant International, and Sebastian Schelter (BIFOLD & TU
Berlin) joins the Program Committee.

The banner photo's credit, which its CC BY-SA licence requires, no longer sits under the banner: it
shows at the foot of the photo when the banner is hovered, tapped on a touch screen, or a credit link
has keyboard focus, as the organizers asked, and stays in the page for screen readers. The photo is
encoded at a lower quality, which its veil hides, to keep the Lighthouse score at 100.

The organizers' fifth round. The page is a centred frame of 900px, as on QuaLLM-KG 2026, rather
than running edge to edge. The banner is a photo of Lille's Grand'Place at dusk, credited as its
licence requires; its Lighthouse budget allows a largest paint of 2000 ms instead of 1200 ms
for the photo. The Program section and its menu link are left out until there is a program; its old
addresses lead to About meanwhile. A keynote whose talk is not yet known reads "To be announced"
once, not for each of its title, abstract and biography. Jesualdo Tomás Fernández Breis (Universidad
de Murcia, IMIB-Arrixaca, Spain) rejoins the Program Committee, which now ends on "To be completed."
The banner's ribbons and their drift are gone.

Submission ends as the previous edition's did: "Authors must format their submissions according to
the CEUR-WS proceedings template, and all submissions in PDF format should be submitted here." The
template links to CEUR-WS's instructions, and "here" is a placeholder until `submissionUrl` is set.
The box announcing the link, the submit button and the "to be announced" sentence are gone. The next
deadline is bold red, without its yellow background. Affiliations are slightly smaller so each name
and affiliation keep to one line; the keynote speaker's too, now above the talk rather than in a
narrow column.

The previous edition's site exactly, with this edition's content, as the organizers asked. The
banner reads "DQ4AI 2027" in large type over the full title, where and when. The sections and menu
are those of QuaLLM-KG 2026: About the DQ4AI Workshop, Topics of Interest, Submission, Program,
Keynote Speakers, Organizers and Program Committee, each with its title above its content and
ending on "Go to top". Nothing folds away behind "Read more". Submission lists the paper categories
as bullets, then the dates, then the details. The Attend, Policies, Previous editions and Contact
sections are gone, with their content files (`attend.yaml`, `policies.yaml`, `editions.yaml`), the
two photos of Lille, `hostPhoto`, `host.cityUrl`, the policy fields in `cfp.yaml` and the checklist
and FAQ in `submission.yaml`; the contact now closes Organizers, and their old addresses lead to the
nearest section. Accepted papers appear in the program. The topic "Knowledge graphs" is now
"Quality in KGs". The site is always light. The Program Committee no longer lists Fabian M. Suchanek,
Jesualdo Fernandez Breis, Mourad Ouzzani and Nathalie Aussenac, and adds Cinzia Cappiello
(Politecnico di Milano).

One page, as the organizers asked. The whole site is now the home page, in sections: About, Topics
of interest, Submission (with the important dates, paper categories and submission details),
Policies, Program, Keynotes, Accepted papers (once there are papers), Organization, Attend, Contact
and Previous editions; news goes to the RSS feed only. Each section ends on "Go to top ↑", and the
menu, on its own row under the logo on a wide screen, has a link for every section. Submission is organized for authors: where submission stands in a callout first, then
the dates, then a card for each paper category with its page limit at the foot, then the details,
with the checklist and FAQ folded under their own name. The page limits
are set: research papers 6 pages, system and application papers and vision papers 4 pages, all
including references. About shows its first paragraph, and
Submission its key facts, with the rest behind "Read more". Text now runs the full width of the
page. The old page addresses redirect to their sections. The Call for
Papers' banner photo is gone with its page (`cfpPhoto` is removed from `site.yaml`), and a checklist
step's `path` is now an anchor such as `/#dates`. The first edition, QuaLLM-KG 2026 at EDBT/ICDT
2026 in Tampere, Finland, is listed under Previous editions with a link to its site.

Less again, as the chairs asked. The home page goes from the banner straight to "About": the
two-line statement, the "Read the call for papers" button and the key facts are gone, and so is the
unused `exchange` field in `cfp.yaml`. The deadline bar under the header and the theme button are
gone; the site follows the system's light or dark theme, and a small script still keeps statuses and
the flagged date current between rebuilds. The Dates page lists the deadlines and the workshop's day
only, without the calendar and time-zone buttons or the EDBT/ICDT 2027 dates, and once the workshop
date is known the call and Attend give it alone ("Workshop date: 6 April 2027, in Lille, France.").
The footer reads "© DQ4AI 2027 — All rights reserved", as the previous edition's did. The contact
is soror.sahri@u-pariscite.fr.

The organization's root address, <https://dq4ai.github.io/>, can now send visitors to this edition
instead of showing GitHub's 404 page. The redirect pages are in `org-root/`, with the steps to
publish them from a `dq4ai/dq4ai.github.io` repository, which needs an owner of the organization. A
step in `docs/NEW_EDITION.md` moves the redirect each year.

The audit of the live site after each deploy uses the same budgets as CI, including the Call for
Papers' own phone budget, which it was missing.

The layout of the previous edition's site, as the organizers asked. The home banner reads, one line
each: "Second International Workshop on", "Data Quality for Artificial Intelligence (DQ4AI 2027),",
"co-located with EDBT/ICDT 2027, Lille, France" and "(April 6, 2027)". The home page shows the full
"About the DQ4AI Workshop" and every topic; topics are now a heading over bullet points, on the home
page and in the call, and `cfp.yaml` gives each topic `items` instead of one `description` (the
bullets keep the sentences' own words). The call shows the whole scope and lists paper categories as
one bullet each, with nothing to click open. Names are in red and affiliations in the text colour.
The footer is one line with the workshop's name and no menu; each page ends on "Go to top ↑". The
workshop is on 6 April 2027; paper submission closes 15 January 2027, notification is 20 February
and camera-ready papers are due 5 March, all AoE. Divesh Srivastava's affiliation is AT&T Labs
Research, Bedminster, NJ, USA.

A finished phone view. On a phone the Call for Papers opens on a photo card of the Grand'Place, the
belfry and the Vieille Bourse, with the title and lede on paper below it like every other page,
instead of a navy panel. The photo is a small 16:9 crop made at build time; as the page's largest
paint it takes about 1.95 s in Lighthouse's phone run, so this one page now has its own budget
(performance at least 0.99, largest paint under 2 s) while every other page keeps 100 and 1.2 s. The host city photo on Attend becomes a 3:2 crop on a phone rather than a sliver of the whole
panorama. Every label and value now stack the same way on a phone, on every page. A list that ends a
section no longer draws a second rule, the coffee break is set in the page's type, the topic tags
share rows, the footer links flow without splitting, the Submit button has room before the next
section, and both "to be announced" sentences in the call look alike. The photo credits now say the
photos are cropped as well as resized.

The home page opens with a soft banner, in the spirit of classic workshop sites: the title, the
edition and where it meets, centered over ribbons of colour. The ribbons are the logo's two
directions, navy flowing in from the left and teal from the right, meeting under the title, and drift
in once on arrival. They follow the theme, stay still with reduced motion, and are left off print.
The record no longer repeats where the workshop is. Home is back in the menu at every width.

Less at once, so a first visit invites rather than overwhelms. The home page opens with the two-way
statement and one button, a record of four facts (next deadline, workshop date, where, keynote), the
topics as tags, one paragraph on the goal, and the latest news in one line. Proceedings, communities,
the keynote section and the full scope now live one click away. The menu keeps five pages; Submission,
Keynotes and News move to the footer. The Call for Papers opens its scope on the goal with the rest
folded under "More on the scope", lists paper categories as titles that open onto their description,
and says the facts not yet known in one sentence instead of a row of "To be announced" each. The
unused `communities` field is gone from `cfp.yaml`.

Simpler and warmer, after the organizers' review. Serif type on a warm paper background, the topics
as a plain list of titles without icons, and a brighter photo behind the Call for Papers title. The
Call for Papers reads straight through: the links bar and the section on related venues are gone,
as is the matching section on the home page. The Organization page opens with the Honorary Chair and
lists each person on one line, "Name, Affiliation, Country", the name linking to their profile. The Program
Committee is now in alphabetical order of the names as they read, first name first.

The header now stays on screen while scrolling, so any page is one click away. The host city photo is
now the Grand'Place at dusk and links to a description of Lille, and the Call for Papers opens with a
panorama of the square behind its title.

New identity built around a logo and topic icons. The logo, a two-way loop around checked data, is in
the header and footer, and in the favicon and social images. The site's colors now come from it:
navy and teal, with amber kept for the next deadline. The home page opens with the logo and the eight
topics as icon tiles, each leading to its full description in the call for papers.

Motion and feedback: the home logo settles once on load, the phone menu fades open, and controls
respond to hover and press. A theme switch now changes everything at once, section links jump instead
of scrolling for over a second, and all of it respects the reduced motion setting.

Fixed after a review of how visitors use the site. Organization and Attend now say how to contact
the organizers, or that a contact is coming. A closed deadline stops being "next" as soon as it
closes, on every page, the submit button goes with it, and the daily rebuild now runs just after an
AoE day ends. The phone menu button stays where it is, says "Close" when open, closes when tapping
elsewhere, offers Home, and still works if scripts fail to load. The paper template can be a link.
Inner pages say what the event is. Times in another time zone name the day when it differs, and the
choice carries across pages. Rows and tables share one edge, printed programs keep their abstracts,
calendar entries name the workshop, and pages hold up with a very large browser font. Late fonts no
longer move the page. Terms are the same across pages.

Redesigned as a data record. Every page now shares one layout, with section names in a left column
and facts set as rows of label and value. Values not yet known appear as quiet empty cells, the next
deadline is the one flagged cell, and the home page opens with what is known. Removed the color band
on every page, the circles diagram, the pills and the topic numbers. New wordmark, favicon and social
images. Fixed screen readers hearing each heading twice, and scrolling tables that the keyboard could
not reach.

Fixed after review of the redesign: an extended deadline now says so even when it is not the next
one, the navigation stays visible on small laptops, long links no longer make phone pages scroll
sideways, and a keynote speaker not yet known no longer appears as a raw "TBA". Unknown values now
read "To be announced" everywhere, or "Not recorded" for a past edition. Section titles can be
selected again, with their link beside them rather than around them. The footer offers the calendar
only once deadlines have dates, empty home page sections are left out, the dates table fits phones,
printed pages use document sizes, and the home page's statement is its own field in `cfp.yaml`.

Added a photo of Lille to the Attend page, with its credit and a note that it shows the host city,
not the workshop venue. The build now fails if such a photo lacks its author, license or source.

Redesigned around the workshop's purpose: the home page now leads with the two-way relationship
between data quality and AI, with a diagram, the communities involved and full topic descriptions,
under a new color identity.

Added a collaboration guide and a structured content request form.

Clearer for visitors: the home page no longer offers a submission link that does not exist yet,
conference dates are kept apart from the workshop date, unknown details are listed once, extended
deadlines say which date is current, and page limits and policies are easier to find. Search results
now name the workshop and its host. Also fixed the mobile menu's keyboard order, the deadline bar
covering headings on phones, and the theme not following across tabs or the Back button.

The host conference's dates can no longer be misread as the workshop's in structured data or the
deadlines calendar, and the home social image no longer repeats its title.

## 1.0.0 (2026-11-06)

First release of the DQ4AI 2027 website: all pages, validated content, calendar files, plain-text
CFP, RSS, social images, and automated checks and deployment.
