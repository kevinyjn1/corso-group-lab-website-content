# Corso Group website: the content

This repository holds the words and lists of the Corso Group website: its papers, people, talks,
releases, courses, and research areas. Each entry is one small text file. The website's design and
code live in [another repository](https://github.com/kevinyjn1/corso-group-lab-website).

When anything here changes, the website is rebuilt and published by itself, usually within three
minutes.

## Changing the website

There are three ways. All of them end the same way: a change to a file in this repository, which
is checked and then published.

The [Website updates page](https://kevinyjn1.github.io/corso-group-lab-website-content/admin/)
puts the first and the third in one place: it lists the drafts that are waiting for approval,
shows each one as it will look on the website, and has a box to ask for a change. It also says
when the monthly review last ran and when the next one runs, and **Check again** reads the
lists from GitHub once more. The buttons that change something open the GitHub pages described
below, where you confirm.

### 1. Ask in plain words

Anyone with write access to this repository can ask for a change the way they would in an email.

1. Open **Issues**, press **New issue**, and choose
   [**Ask for a change to the website**](https://github.com/kevinyjn1/corso-group-lab-website-content/issues/new?template=request.md).
2. Write what should change. For example:
   - "Add this paper: https://arxiv.org/abs/2611.19559"
   - "Jane Doe defended in May 2026 and is now a research scientist at Example Labs."
   - "The code link on the 2018 paper on bimodal sparse coding is dead. Remove it."
3. A few minutes later a pull request appears, linked from the issue, with the change drafted.
   Open **Files changed** to see exactly what will change, line by line.
4. Press **Merge pull request**. The website shows the change about three minutes later.

If the draft is not right, say so in a comment on the issue ("the year is 2025, not 2026") and it
is drafted again. To drop it, close the pull request. Nothing is published until someone merges.

The draft is written by an AI model that is given no tools. It reads the request, the public
record of any arXiv or DOI link in it, and the entries the request is about, and it proposes
whole entries. It is told to ask when something is missing rather than guess, and its questions
come back as a comment on the issue. It can add, change, and remove entries: papers, people,
talks and press, code and data, courses, and the text of the research areas. It cannot change
the design, the text of the pages, or pictures. Those are in the code repository, and are for
the manager.

### 2. Edit an entry yourself

Each entry is one small text file, and GitHub can edit it in the browser.

- **To change an entry**, open its folder (`publications/`, `people/`, and so on), open the file,
  press the pencil, change the line, and press **Commit changes**.
- **To add an entry**, open the folder, open a similar entry to copy from, then choose
  **Add file**, **Create new file**, name it in lower case with hyphens and `.yaml` at the end,
  paste, change the values, and commit.
- **When someone graduates or leaves**, open their file under `people/`, change `status` to
  `alumni`, and fill in the year. Do not delete them: alumni are listed on the site.

A mistake cannot break the website. A change that fails a check is not published, and a note
says which entry and which line (see below).

### 3. Tell the manager

Send the change to the website's manager, who makes it one of the two ways above.

### What to write

The site speaks for a research group, and a wrong fact on it is worse than a missing one.

- State only what a public source says in so many words: the paper, the venue's page, the
  person's own page. Titles, awards, dates, counts, and the word "first" are the usual mistakes.
- Use the item's own title, and the link to the item itself, with nothing after a "?" that tracks
  who shared it.
- Nothing unpublished: no results under review, no internal numbers, no slides that are not public.
- Everything saved here is public at once and stays in the history, so never paste anything
  private.

### If a change does not appear

Before anything is published it is checked. A change that fails a check is not published, and the
website stays as it was. The usual causes are a link that does not start with `https://` and a
required line left out.

When that happens, a note titled "A change to the website could not be published" appears under
[Issues](https://github.com/kevinyjn1/corso-group-lab-website-content/issues) and says which entry
and which line. Fix the entry and save it again. The note closes by itself once a publish goes
through.

## Managing the website

One person, the manager, looks after access and the rare thing that needs a decision. It takes a
GitHub account with write access to this repository. It does not take programming.

| To do this | Do this |
| --- | --- |
| Let someone change the site | In **Settings**, **Collaborators**, add their GitHub account. They can then ask in plain words, edit entries, merge, and start a monthly review. |
| Stop someone changing the site | Remove them from **Collaborators**. It takes effect at once. |
| Undo a change | On GitHub, open **Commits**, find the change (each one names who made it), open it, and choose **Revert**. That publishes the earlier version again. |
| Publish again by hand | Open **Actions**, choose **Publish**, and press **Run workflow**. Do this after the website's code has changed, or wait for the nightly run. |
| See why a publish failed | Open **Issues**, or the failed run under **Actions**. |
| Draft a request again | Open **Actions**, choose **Request**, press **Run workflow**, and give the issue's number. |
| Run the monthly review now | Open **Actions**, choose **Monthly review**, and press **Run workflow**. Anyone with write access can. **Run the review now** on the Website updates page opens that same GitHub page. |
| Check that the monthly review still works | The same, with **Rehearsal** ticked. It hides the four newest papers that have an arXiv or DOI link from its own copy of the content, and opens an issue that says whether it found them again and how its drafts differ from the entries. Nothing on the website changes. |
| A nightly or monthly run has stopped | GitHub pauses scheduled runs in a repository that has had no change for 60 days. Open **Actions**, choose the workflow, and press **Enable workflow**. |

To be told when a publish fails or a monthly review arrives, press **Watch** on this repository
and choose **All Activity**.

### The monthly review

On the first of each month the website checks itself and sends the manager a proposal. It
looks for papers that public indexes list and the site does not, for new talks and articles
about the group in a list of feeds, for links that no longer work, and for entries that look
out of date. Nothing it finds is published until a person approves it.

It finds a paper by its author. It asks two public indexes, OpenAlex and arXiv, for work from
the last nine months: OpenAlex for everything filed under Prof. Corso's author ID there, arXiv
for authors with his family name. From both it keeps only a paper that prints his name in one
of the three spellings it knows. So a paper by a member of the group that does not list him as
an author is not found, and neither is one the indexes have not caught up with. Ask for those
in plain words (above).

The proposal arrives as a pull request titled "Monthly review, <month>", under
[Pull requests](https://github.com/kevinyjn1/corso-group-lab-website-content/pulls). In it:

1. Read the list at the top. Each proposed entry names its source: open the source and check
   the entry against it. Titles, author lists and dates are copied from the source by a script.
   The research areas and the one-sentence summaries were chosen by an AI model and are the
   part most worth a second look.
2. Open **Files changed**. To correct an entry, use the pencil on that file. To leave one out,
   delete that file from the pull request (the three dots on the file, **Delete file**).
3. Press **Merge pull request**. The entries are published within three minutes. To decline
   everything, press **Close pull request** instead.
4. Below the entries are the links that stopped working and the entries that may be out of
   date. Those are for a person to decide: the review does not change or remove anything that
   is already on the site. To fix one, ask in plain words (above).

A month with nothing new but something to fix arrives as an issue instead, and a month with
nothing to say sends nothing. If a proposal is still open when the next month's arrives, the
newer one replaces it.

The review drafts entries with an AI model. One run asks the model one question. If the model
cannot be reached, the review still runs and lists what it found; it only stops drafting the
entries, and says so.

The review only knows the sources it is given: the indexes, the list of feeds, and the rules
for what counts as out of date. They are listed, with how to change them, in the
[code repository](https://github.com/kevinyjn1/corso-group-lab-website#the-monthly-review).

### The connection to the AI model

The monthly review and the plain-words requests ask Anthropic's Claude API. No key is stored
anywhere. Each time, GitHub vouches for the run ("this is the main branch of this repository"),
and the Claude API, which has been told once to trust exactly that, hands back a pass that lasts
ten minutes.

- **Where it is set up.** In the [Claude Console](https://platform.claude.com/), on its
  **Workload identity** page: one rule for GitHub Actions that names this repository and its
  `main` branch. The Console account should belong to the group, not to one person, and
  its workspace should have a monthly spending limit (set on the Console's
  [Spend limits](https://platform.claude.com/spending/spend-limits) page).
- **Making the rule again**, in a new account or after it was removed. On the Workload
  identity page, **Connect workload** asks four things in turn: who vouches (GitHub Actions),
  the rule (this repository's owner, its full name, and the branch `refs/heads/main`), which
  workspace and service account the pass is for, and a test. For **Allowed events** choose
  **Any event**. The other choice, "Only push", is the default and refuses every run here: the
  review and the requests start on a schedule, by hand, or from an issue, never from a push.
  The rule still admits only runs on this repository's `main` branch. The last step shows four
  IDs.
- **What this repository holds.** Those four IDs, under **Settings**, **Secrets and
  variables**, **Actions**, **Variables**: `ANTHROPIC_FEDERATION_RULE_ID`,
  `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID` and `ANTHROPIC_WORKSPACE_ID`.
  They are not secrets: they are useless without GitHub's word that the run is this
  repository's. To test a new rule, run the monthly review by hand with its **Rehearsal** box
  ticked.
- **If it stops working.** The review or the request says so in plain words and nothing else
  breaks. The usual causes are a rule that was removed, a spending limit that was reached, or a
  model that was retired (the message names it; the line to change is in the code repository,
  `scripts/review/ask.mjs`).

### Handing the site to the next manager

The site should belong to an organization the professor owns, with two owners, so that it never
depends on one student's account. To hand over, an owner adds the new manager to the organization
with write access to both repositories and removes the old one. Nothing else moves.

If the repositories themselves are ever moved to another owner, four things need doing:

1. Change `CODE_REPOSITORY` in `.github/workflows/publish.yml` to the code repository's new name,
   and the links in this file.
2. Add the people who may change the site as collaborators (or as members with write access).
3. Publish once by hand. The website's address changes with the owner unless a university name
   already points to it.
4. For the monthly review and the requests: change `CODE_REPOSITORY` in
   `.github/workflows/monthly-review.yml` and `.github/workflows/request.yml` the same way. In
   the Claude Console, change the rule to name the repository's new owner, and check that the
   IDs are still under this repository's variables.

## How it is kept safe

The website is static: no server, no logins, no forms. What can go wrong is that its content is
changed by someone who should not, or by a mistake. So this repository is treated as untrusted,
and the checks are made by the code, which lives in another repository.

On every publish, in `.github/workflows/publish.yml`:

1. **The content gate** (in the code repository, `scripts/content-gate.mjs`) reads this repository
   and copies only what it recognizes: the six folders, plain `.yaml` files with simple names, each
   holding one entry of a sane size. Everything else is left behind, including this file. Nothing
   here is ever run as a program.
2. **The content rules** (`src/content.config.ts`) check every line of every entry: text where text
   belongs, a number where a number belongs, a choice from the list, and links that are ordinary
   web addresses. A line the site does not know is refused.
3. **The site is built and every page is tested**: it loads without an error, shows its pictures,
   fits the screen, links only to real places, and runs no code but the site's own.

Only then is it published, and only from the `main` branch. Only people who were added to this
repository can change `main`. The worst a mistaken or stolen account could do is change words
and links, which the history shows and one click undoes.

A publish replaces the whole site. So that a page someone opened just before a publish is still
drawn as it was, each publish also carries the style sheets and pictures of the publishes before
it, for 30 days after they were replaced (in the code repository, `scripts/keep-files.mjs`). It
fetches them from the live site, only from the one folder that holds such files, and it never
stops a publish.

The two workflows that use an AI model (`monthly-review.yml` and `request.yml`) are held to the
same line:

- **They propose and never publish.** What they draft reaches the site only when a person merges
  it, and then through the three checks above like any other change.
- **The model has no tools.** It cannot open a page, read a file, or run anything. It reads the
  text it is sent and answers in a fixed form. What it answers is treated as untrusted: a script
  keeps only whole entries in the six folders that pass the gate and the rules.
- **No key is stored.** The one job that asks the model signs in through GitHub's word for the
  run, described above. The job that can write to this repository cannot reach the model, and
  the job that can reach the model cannot write.
- **Only the group can spend.** The monthly review runs on its schedule or when someone with
  write access starts it. A request is drafted only when the person asking has write access
  here; anyone else's issue is left alone.

## The files

| Folder | One file per | Notes |
| --- | --- | --- |
| `publications/` | paper | |
| `people/` | person | current members and alumni |
| `media/` | talk, podcast, article, or essay | |
| `resources/` | dataset or software release | |
| `courses/` | course | |
| `areas/` | research area | a fixed set of six; their text can change |

A file's name, without `.yaml`, is the entry's address on the site (for example
`#li2026mistake` on the Publications page), so files are not renamed once they exist.
