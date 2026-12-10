# Corso Group website: the content

This repository holds the words and lists of the Corso Group website: its papers, people, talks,
releases, courses, and research areas. Each entry is one small text file. The website's design and
code live in [another repository](https://github.com/kevinyjn1/corso-group-lab-website).

When anything here changes, the website is rebuilt and published by itself, usually within three
minutes.

## Editing the website

You do not need to know anything on this page to edit the site. Open the editor, change a form,
and save:

**<https://app.pagescms.org/kevinyjn1/corso-group-lab-website-content>**

- **Signing in.** The website's manager invites you by email. Open the editor, enter that email
  address, and type in the six-digit code it sends you. No password, no GitHub account.
- **Adding something.** Choose a list on the left (Publications, People, Talks, press, and essays,
  Code and data, Courses), start a new entry, fill in the form, and save. Boxes that do not
  apply can stay empty.
- **Changing something.** Find the entry with the search box, open it, change it, and save.
- **When someone graduates or leaves.** Open their entry under People, change "In the group now?"
  to Alumni, and fill in the year. Do not delete them: alumni are listed on the site.
- **Seeing it live.** Give it three minutes, then reload the website.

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
required box left empty.

When that happens, a note titled "A change to the website could not be published" appears under
[Issues](https://github.com/kevinyjn1/corso-group-lab-website-content/issues) and says which entry
and which box. Fix the entry in the editor and save it again. The note closes by itself once a
publish goes through.

## Managing the website

One person, the manager, looks after access and the rare thing that needs a decision. It takes a
GitHub account with write access to this repository. It does not take programming.

| To do this | Do this |
| --- | --- |
| Let someone edit | In the editor, open **Collaborators** and add their email address. Use their university address. |
| Stop someone editing | Remove them from **Collaborators**. It takes effect at once. |
| Undo a change | On GitHub, open **Commits**, find the change (each one names who made it), open it, and choose **Revert**. That publishes the earlier version again. |
| Publish again by hand | Open **Actions**, choose **Publish**, and press **Run workflow**. Do this after the website's code has changed, or wait for the nightly run. |
| See why a publish failed | Open **Issues**, or the failed run under **Actions**. |
| Cut the editor off entirely | In GitHub's **Settings**, **GitHub Apps**, suspend or uninstall "Pages CMS". Entries can still be edited as files on GitHub. |

| Run the monthly review now | Open **Actions**, choose **Monthly review**, and press **Run workflow**. Only the repository's owner can. |
| Check that the monthly review still works | The same, with **Rehearsal** ticked. It hides the four newest papers from its own copy of the content, and opens an issue that says whether it found them again and how its drafts differ from the entries. Nothing on the website changes. |
| A nightly or monthly run has stopped | GitHub pauses scheduled runs in a repository that has had no change for 60 days. Open **Actions**, choose the workflow, and press **Enable workflow**. |

To be told when a publish fails or a monthly review arrives, press **Watch** on this repository
and choose **All Activity**.

### The monthly review

On the first of each month the website checks itself and sends the manager a proposal. It
looks for the group's papers that public indexes list and the site does not, for new talks and
articles about the group in a list of feeds, for links that no longer work, and for entries
that look out of date. Nothing it finds is published until a person approves it.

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
   date. Those are for a person to fix in the editor: the review does not change or remove
   anything that is already on the site.

A month with nothing new but something to fix arrives as an issue instead, and a month with
nothing to say sends nothing. If a proposal is still open when the next month's arrives, the
newer one replaces it.

The review drafts entries with an AI model, which needs a key: an Anthropic API key stored
under **Settings**, **Secrets and variables**, **Actions**, as `ANTHROPIC_API_KEY`. It should
belong to the group, not to one person, and have a monthly spending limit set in the Anthropic
Console. One run asks the model one question. Without a key, or if the key stops working, the
review still runs and lists what it found; it only stops drafting the entries, and says so.

The review only knows the sources it is given: the indexes, the list of feeds, and the rules
for what counts as out of date. They are listed, with how to change them, in the
[code repository](https://github.com/kevinyjn1/corso-group-lab-website#the-monthly-review).

### If the editor shows the forms but will not save

A red message that says "Resource not accessible by integration" comes from GitHub, not from the
form: the editor's app has no right to write to this repository. Signing in to the editor is not
enough, and the forms still appear because this repository is public. On GitHub, open
**Settings**, **Applications**, **Pages CMS**, **Configure**, choose **Only select repositories**,
select this repository and no other, and save. Then reload the editor and save again.

### Handing the site to the next manager

The site should belong to an organization the professor owns, with two owners, so that it never
depends on one student's account. To hand over, an owner adds the new manager to the organization
with write access to both repositories and removes the old one. Nothing else moves.

If the repositories themselves are ever moved to another owner, four things need doing:

1. Change `CODE_REPOSITORY` in `.github/workflows/publish.yml` to the code repository's new name,
   and the links in this file.
2. Install Pages CMS on this repository under the new owner ("Only select repositories", this one
   only), and invite the editors again.
3. Publish once by hand. The website's address changes with the owner unless a university name
   already points to it.
4. For the monthly review: change `CODE_REPOSITORY` in `.github/workflows/monthly-review.yml` the
   same way, put the manager's GitHub name in the line of that file that says who may start a
   run, and store the group's key again as the secret `ANTHROPIC_API_KEY` (secrets do not move
   with a repository).

## How it is kept safe

The editor is an outside service. It can write to this repository and to nothing else: it is not
installed on the code repository at all. So this repository is treated as untrusted, and the
checks are made by the code, which the editor cannot reach.

On every publish, in `.github/workflows/publish.yml`:

1. **The content gate** (in the code repository, `scripts/content-gate.mjs`) reads this repository
   and copies only what it recognizes: the six folders, plain `.yaml` files with simple names, each
   holding one entry of a sane size. Everything else is left behind, including this file and the
   editor's settings. Nothing here is ever run as a program.
2. **The content rules** (`src/content.config.ts`) check every box of every entry: text where text
   belongs, a number where a number belongs, a choice from the list, and links that are ordinary
   web addresses. A box the site does not know is refused.
3. **The site is built and every page is tested**: it loads without an error, shows its pictures,
   fits the screen, links only to real places, and runs no code but the site's own.

Only then is it published, and only from the `main` branch. The worst an intruder with an editor's
access could do is change words and links, which the history shows and one click undoes.

The monthly review (`.github/workflows/monthly-review.yml`) is held to the same line. It proposes
and never publishes: its entries reach the site only when a person merges them, and then through
the three checks above like any other change. Its AI model is given no tools, so it cannot open
a page, read a file, or run anything; it answers a fixed set of questions, and every fact in an
entry is copied from the source by a script. The key for the model is the one secret in this
repository. Only the step that sends the request is given it, and only the schedule or the
repository's owner can start a run, so the editing tool cannot spend it.

`.pages.yml` describes the editor's forms. It makes editing pleasant; it is not a safeguard. The
three checks above are, and they do not read it.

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
