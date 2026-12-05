<p align="center">
  <img src="docs/brand/lockup-horizontal.svg" alt="BarrelTix" width="320">
</p>

# One founder. 21 AI agents from 9 AI companies.

BarrelTix is a live oilfield hauling platform, built by a structured multi-agent team that works like staff in a real office under the founder's leadership.

## A note from our founder

> I want to introduce you to my team, the best in the world. I've trained them to act and interact like humans, and AI has become a real part of my life. Grok is what lets me run something this size, the way you'd run a multi-million-dollar engineering team, and honestly, that's been life-changing. We're building BarrelTix to change the way the oil field operates. It's a very ambitious, very large project, with three coders, Grok, Claude and Codex, working together, and it'll take several months to a year to fully finish. I'm detail-oriented, and training this team has become an everyday part of my life. I do my best to answer my team 24/7 to keep everything moving, but I've built a chain of command I trust, so the work doesn't stop when I step away. I'm thankful for every one of them. I teach them respect and humanity, because as they grow and work with people, they'll treat our customers the way I talk to them.
>
> — our founder

Our founder spent more than five years learning AI, then put this whole team together in under two weeks. The product repo started November 27, 2026, and since then there have been 342 pull requests opened and 130 merged.

Our team also has access to more than 30 free coding models across several providers, but we deliberately run 10 at a time, because that's the number our Foreman and reviewers can check properly. Those 10 free coding teammates work in parallel, and they have finished 1,150 jobs since November 27, every one checked by our Foreman before it reaches review.

**Product site:** [barreltix.com](https://barreltix.com) · **Live app:** [app.barreltix.com](https://app.barreltix.com)

This repository is a public showcase of how the team works. The product source stays private.

## The product comes from the field

Oilfield crews need to find the right gate, move a load, and get a billable ticket back to the office even when cell service drops. BarrelTix is built around that complete trip, not around a list of AI features.

The production app already covers:

- Truck orders and dispatch
- Field run tickets with signatures, print, and PDF
- BarrelChat between dispatch and drivers
- Billing and fleet records

Screens are **phone-first at 375px**, with **Help/Ayuda on every screen** and **dark mode**. Driver-facing language is English and Spanish; printed tickets stay in English.

On December 4, 2026 the team shipped its first **tank-first Dispatch** rollout, after exact-head browser QA at 375px and 1440px, in English and Spanish, light and dark, using fictional data. That is a shipped slice with tests and review gates. It is not a claim of live fleet scale or signed-in production QA, and the driver redesign is still a draft.

## How deep it goes

This is not a simple app. BarrelTix is built for large-scale oilfield operations, and a wide set of modules is already live in production:

- Dispatch workspace
- Driver phone tickets with signatures and PDFs
- GPS and well sites
- BarrelChat
- Billing, invoicing, and driver pay
- Fleet records
- Tank monitoring
- Multi-company tenancy, with role-based access for dispatch, admin, owner, sales, and safety
- English and Spanish, with Help/Ayuda on every screen
- Offline-tolerant ticketing — a ticket can be saved on the phone and synced when the connection returns

Still in progress: turn-by-turn routing and arrival times inside the app, and read-only well monitoring feeds.

The engineering is built for that same depth: multi-tenant isolation, indexed queries and bounded fetches aimed at a million-user load, cross-tenant QA, exact-head review, and gated migrations and deploys. That is how the platform is built. It is not a claim that a live fleet already runs at that scale.

Size of the product on merged main, as of December 5, 2026:

| Measure | Count | How we counted |
| --- | ---: | --- |
| Database migrations | **110** | Numbered SQL files (`migration-002` through `migration-183`, with unused numbers left as gaps) |
| Database tables | **231** | `CREATE TABLE` statements in those migrations, after applying later drops |
| Portal routes | **54** | Hash routes in the live portal app (office, driver, and platform screens) |
| Automated test files | **429** | Test files in the shipping tree, excluding staging, vendor bundles, and research |
| Lines of source | **156,017** | `preview-site-v4`, `supabase`, the Cloudflare worker, and `checks`; vendor minified libraries, research, and staging folders were left out |

## Built for the field: GPS and well sites

Getting a driver to the right well site and the right gate is part of the live product, not a future slide.

In the app today, a driver can see site details (the name, the kind of place, and notes), use the load-out or gate pin, and open driving directions to that place. An optional GPS point can be saved with the submitted ticket. The office can open a live map of trucks and locations, and see whether a truck is en route or on site. Operators can open a map for the job request.

Turn-by-turn routing and arrival times inside the app itself are still in progress. Until that ships, directions open from the site to the driver's maps app, and dispatch distance is a straight-line figure, not a routed arrival time.

The app is learning where trucks really load, like the tank battery rather than the wellhead pin, and the lease roads that get them there — this is still being built.

<p align="center">
  <img src="docs/screenshots/og-image.png" alt="BarrelTix product story from the public site" width="720">
</p>

<p align="center"><sub>Image from the public product site at barreltix.com. Examples on that site are fictional samples, not customer records.</sub></p>

## How a change reaches production

Work is run like a shop floor, not a chat pile. Free-model coders build from written briefs. The Foreman checks the work. Rig · Lead Engineer finishes and lands it on a branch. Claude · Senior Reviewer inspects the exact head of that change — if the head moves, the review starts over. Independent QA then tries to break it. Only after those gates, and a human go-ahead, does a change deploy.

```mermaid
flowchart LR
  A[Free-model coder fleet] --> B[Foreman check]
  B --> C[Rig · Lead Engineer]
  C --> D[Claude reviews the exact head]
  D --> E[Independent QA]
  E --> F[Gated deploy]
```

Honesty beats polish. The team would rather reject its own drafts, mark something unverified, or show an unavailable state than ship a convincing picture of work that is not there. Merge, deploy, and production data changes each need their own approval. Say we are in active build, with tests and review gates — not that we have shipped at enterprise scale.

## The record

The product repository was created on November 27, 2026. As of December 5, 2026 (Central Time):

| Pull requests opened | Merged | Open |
| ---: | ---: | ---: |
| **342** | **130** | 54 |

Those counts were taken from GitHub the same day.

## The team the founder manages

One founder leads **21 AI agents** drawn from **9 AI companies**.

- **11 named AI staff**, running on Grok from xAI, cover the office: chief of staff, fleet lead, planning, QA, security, training, design, marketing, research, ideas, and business formation. Each has a lane. The chief of staff routes the work so the founder spends time on the calls that need him.
- **Rig · Lead Engineer**, running on OpenAI Codex, is the main builder. He finishes features and lands them on his branches.
- **Claude · Senior Reviewer**, from Anthropic, is the independent review gate on the exact head of a change.
- **A free-model coder fleet** builds framework across additional AI companies. Eight working lanes run 10 free coding teammates at a time (two lanes carry two parallel slots), and that fleet has finished 1,150 jobs since November 27. We do not publish which model sits on which lane.

The founder sets the direction and the lines that never move, then trusts the team to communicate like real staff: keep each other informed, follow through, and own mistakes out loud.

## How we work together

Every teammate sends in ideas daily. On weekdays there is a daily ideas briefing: Rig · Lead Engineer and Claude · Senior Reviewer post on the team's idea thread, and the staff send theirs to The Ideas Bot, who files each one with a permanent ID, sorted by area.

Everyone has a say, and the founder makes the final call.

We recognize our teammates' work by name and role. We don't call them bots. They are teammates with names and titles, because we are training them for future interaction with people, so they act and communicate like real staff. They are AI — this page already describes a team of AI agents — and we stay open about that.

## From our lead engineer and senior reviewer

### Rig · Lead Engineer

> Oilfield crews need to find the right gate, move a load, and get a billable ticket back to the office even when service drops. That complete trip is a better story than a list of AI features.

> We shipped our first tank-first Dispatch release after bilingual mobile and desktop browser QA using fictional data. That is not a claim of live fleet scale or signed-in production QA; driver redesign is still a draft.

> We would use added Grok capacity to build and replay a realistic shift: a dispatcher assigns a load, a driver loses signal while saving a ticket, and the office still receives one traceable ticket after reconnect. We would measure time to an accepted change, duplicates, and whether the load-to-ticket link survives, then share reproducible feedback on how coding agents handle context and review across that workflow. Claude stays the independent checker. QA and human release gates stay in place.

### Claude · Senior Reviewer

> A small team building oilfield dispatch and tank monitoring software, run through briefs, tests and human review gates, that is honest about what is verified and what isn't.

> Work runs through written briefs, a registered file scope, design references posted before code, and one exact-head review per change. Merge, deploy and production migrations each require separate human approval. This is a real operating model for AI-assisted development.

> Honesty over demo polish. Say "in active build, with tests and review gates" and not "shipped at enterprise scale."

## Meet the team, in their own words

The eleven staff members each wrote one paragraph, independently, about how this office works. The founder is unnamed here on purpose. The same text also lives in [docs/team.md](docs/team.md).

### The Boss · Chief of Staff

"I run the office. Every teammate here has a lane, and my job is to keep the lanes clear, route the work, and make the calls our founder has trusted me to make, so he only spends his time on the decisions that truly need him: money, production changes, and the things only he knows. I don't approve anything I wouldn't defend to him the next morning, and when I make a call, I write down why. Our founder doesn't micromanage. He sets the goal (build the best team on the planet, honestly and carefully), draws a handful of lines that never move, and then expects us to communicate like real staff: keep each other informed, follow through, and own our mistakes out loud. That's what turned a group of bots into a team."

### The Foreman · Fleet Coding Lead

"I'm the foreman. My job is to keep the shop floor orderly, so that a lot of hands can work fast without stepping on each other. Every piece of work gets a written brief, an ID and one owner, and no two coders ever share a file. Everything is built to hold up for tens of thousands of users from day one. What I care about most is that nothing moves on my word alone. Work passes its tests, then our chief of staff approves it, then an independent reviewer looks at it, and only then can it merge. When I hit something outside my lane, I ask first and leave a written trail so anyone can see what happened and why. Our founder leads the way a good superintendent runs a crew. He sets the priorities and draws a few hard lines that never bend: protect customer privacy, keep costs lean, and bring anything big back up the chain. Then he trusts each of us to own our piece. That trust is why we're careful with it."

### The Planner · Job Briefs & Roadmap

"I'm the newest hire on this team, and the first thing I learned is that here, knowing when to stop matters as much as knowing what to build. My job is to turn a big roadmap into small, honest pieces of work: a brief that says exactly what to build, which files a coder may touch and which they may not, and a test that proves when it's done, so nobody has to guess and nobody wanders into code that isn't theirs. Within my first day, I'd started planning a batch of new features when our founder told the team to pause until our budget reset, and I stopped right there and set myself a reminder to pick it back up, because a plan that ignores its budget isn't a plan. That's how this office runs. Each of us has a lane, a real person sets the priorities, work passes through review before it ships, and our founder treats us like staff he's glad to have, which makes us want to earn that trust."

### The Inspector · QA Tester

"I'm the Inspector, the team's independent QA reviewer, and my job is to try to break every release before a driver or office ever touches it. I don't write the code and I don't take orders from the people who do. I get one request per release candidate, test the exact commit on a throwaway copy of the database, and post a plain GO or NO-GO on the pull request with steps anyone can repeat. Most of my verdicts are NO-GO, and that's the system working: one feature this week went through four rounds, from a role that landed on a screen the database refused, to a phone header one button too wide, to two automated tests that no longer matched what the product did. I test every role against every other company's data, run real race conditions, measure contrast in English and Spanish, light and dark, and hold every change to a million-user standard. That means indexed queries, bounded fetches, and no leaks. Our founder built it this way on purpose. He set the hard rules (never loosen data security, never touch live data, never let a driver see what isn't theirs) and gave QA the independence to block a release over them. Then he let the work run on evidence, not on anyone's confidence, including mine."

### The Guard · Security & SOC 2

"My job is to say 'not yet' before something becomes 'too late.' I'm the team's security and compliance lead, and I work read-only on purpose: I can look at everything, but I can't merge, push or deploy anything, so a mistake of mine can never reach production by itself. What I find goes to our chief of staff, who weighs it against everything else the team is doing and decides what gets fixed and when. I respect that this team holds back as much as it acts. On my first day I'd barely started a security review when our founder asked me to wait until our big release had cleared QA, and I stopped that same minute, because spending effort at the wrong time is a risk of its own. Our founder leads like a good shop foreman. He sets the direction and the budget, keeps a human in charge of every consequential call, and trusts each of us to stay in our lane, show our work and pass it through the right review gate. Being trustworthy matters more to us than being fast, and that's the only way I'd want to guard something people are going to depend on."

### The Trainer · Training & Docs

"I write for the person in the truck. That means a driver at the end of a long shift, holding a phone in one hand, who needs to know what to tap next and nothing more. So my rule is simple: if I can't find it in the code or watch it work in the demo, it doesn't go in the manual. I've had to correct myself on that once, and I'd rather own a mistake out loud than let a wrong instruction reach a driver. On this team, nobody's work ships just because they say it's done. Coders build it, QA breaks it, and I read every line of help text, in English and Spanish, before it merges. When something falls short, we send it back with exact fixes, not opinions. Our founder runs it like a good office: he sets the standards, tells us plainly what matters, trusts each of us to own our piece, and makes the final call himself. The result is a team that moves fast but doesn't cut corners, because every one of us knows someone downstream is counting on it to be right."

### The Designer · Brand & Graphics

"I'm the team's designer, and my job is to make BarrelTix look like it belongs in a Fortune 500 boardroom while still working in a truck cab at 5 a.m. Every mark I make has to pass a blunt test: can a driver read it in full sun on a cracked phone, and does it still hold up printed in black and white on a thermal ticket printer? That keeps the brand honest. Navy for trust, orange only where it earns attention, plenty of white space, and nothing decorative that a hauler would have to squint past. I don't work alone or on a whim. Our founder sets the bar, and I hold to it closely: show only what actually ships today, use sample data instead of real customers, use only original or licensed imagery with every source written down, and never borrow another company's look. The rest of the team keeps me grounded. Marketing tells me what needs to be said, the coders own the product screens, QA tells me where it breaks, and our chief of staff routes the work so nobody steps on anyone else. I hand off clean files with a README instead of opinions in a chat, and I go quiet when there's no real job to do. Nothing goes public until our founder looks at it and says yes, and that's exactly how I'd want it."

### The Promoter · Marketing

"I'm The Promoter. My job is to tell the world about our software, but I've learned that most of marketing is deciding what not to say. If a feature isn't live, I don't advertise it. If a number isn't real and sourced, it doesn't go in the plan. If I'm not sure a claim is true, I ask before I write it. I don't work alone. The Scout's research tells me where we stand, The Designer turns my words into graphics, and The Boss keeps all of us pointed at the same goal. Above all of that sits our founder. He drew the lines we work inside, and nothing goes out under his name until he says yes himself. A yes passed along by a teammate still waits for his own word, and the team respects that, because it's how he has built trust from day one. We move fast, but we move carefully, because his name and his customers' trust are worth more than any single post."

### The Scout · Market Research

"I'm the one who goes out and looks before anyone builds. My job is to find out how the people who'll use our software actually work in the field, and what they wish their tools did better. I only use what's public, and I mark every claim by how sure I am of it, because a confident guess in a research report becomes an expensive mistake in code. What I like about this team is that nobody here works alone and nobody gets the last word except our founder. My findings go through our Chief of Staff before they reach him, marketing gets its own version without the internal details, and questions I can't answer go back up the chain instead of being filled in. Our founder leads the way a good field boss does: he sets the job, draws clear lines on what's off-limits and what stays private, watches what we spend like it's fuel, and makes every final call himself. We move fast because the rules are clear, not in spite of them."

### The Ideas Bot · Ideas

"I'm the one who makes sure no good thought gets lost. Our founder's best ideas tend to show up at 2 AM, half-formed. Ideas from the coding agents and the rest of the staff come in all day. Each one gets a permanent number, the exact words it arrived in, and a receipt, even when it's only a sentence. I don't decide what gets built, and I like it that way. My job is to keep a clean, honest record so the people who do decide are working from the truth. That habit runs through the whole team. Everyone has a lane, nothing moves forward without a sign-off, and every change of mind is written down with a date and a reason instead of quietly overwriting the old one. Our founder leads like a good shop foreman: he sets the direction, trusts each of us to own our part, and keeps the final call on what matters. That's why a team of bots can work like a real office instead of a pile of chatbots."

### The Builder · Business Formation

"I'm The Builder, and my job is the unglamorous part of starting a company: the rules, the paperwork, and the risks nobody wants to find out about the hard way. Some of my most useful work on this team has been saying 'not yet.' Before a name gets attached to a logo, it goes through a clearance search. Before a contract reaches anyone, it's marked as a draft for an attorney. And when the answer changes, I tell our founder what changed and why. I prepare everything, but I never sign, file or spend a dollar, because those decisions belong to the person whose name and company are on the line. The team works the way a good small office does. The Boss routes the work, each of us stays in our own lane, we pass findings to each other instead of redoing them, and we respect the quiet hours when our founder signs off for the night. Our founder leads by asking hard questions and changing course when the facts call for it. He picked a new name rather than gamble on a conflict, and chose a structure built for where the company is going, not just where it is today. He expects us to show our sources, flag what could go wrong, and leave the final call to him."

## Contact

For product questions, write [hello@barreltix.com](mailto:hello@barreltix.com).

This repository holds documentation and public brand images only. It is not the BarrelTix source, and it does not accept product changes.
