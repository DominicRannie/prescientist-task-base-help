# Task Base Help

The help site for the Letters to a Pre-Scientist task base in Airtable. Pages are plain markdown in `docs/`; the site is built with MkDocs Material and published to GitHub Pages.

## Where things are

| Path | What it is |
|------|------------|
| `mkdocs.yml` | Site settings and the navigation. One line per page under `nav:`. |
| `docs/` | The pages, one folder per section. |
| `docs/assets/` | Screenshots. |
| `docs/stylesheets/extra.css` | Small style additions. |
| `NEEDED-BEFORE-LAUNCH.md` | What is left to do before the site is shared with the whole team. |

## Change a page

1. Open the page's `.md` file under `docs/`.
2. Edit the text. Keep sentences short, write to "you", and give an example for each new idea.
3. Change the `last_updated` date at the top and the "Last updated" line at the bottom.
4. Commit and push the change. The site rebuilds and republishes by itself within a few minutes.

## Add a page

1. Create a new `.md` file in the right section folder. Copy the top block from a neighbouring page and change the title and description.
2. Add one line for it under `nav:` in `mkdocs.yml`. A page that is not in the navigation fails the build.
3. Link to it from at least one related page.

## Turn a planned item into a live page

1. Write the page as a task page: what to do, with an example.
2. Add it to the right section under `nav:` in `mkdocs.yml`.
3. Remove its row from `docs/coming-soon/index.md`.
4. Remove any "Not written yet" block that pointed to it, and link to the new page instead.

## Add a screenshot

Save the image in `docs/assets/`, then add it to the page with a one-line caption:

```markdown
<figure markdown="span">
  ![The Backlog screen with the Mine tab open](../assets/backlog-mine.png)
  <figcaption>The Backlog screen with the Mine tab open.</figcaption>
</figure>
```

Every image needs a caption that says what it shows. Check an image for names before committing it: the repository and its history are public, and real automated tasks carry teacher names. Use invented records for screenshots.

## Preview on your own computer

```bash
pip install -r requirements.txt
mkdocs serve
```

Then open <http://127.0.0.1:8000>. Before committing a larger change, run `mkdocs build --strict`. It fails on a broken link instead of publishing one.

## When the base changes

A change to a form, a button, a status list, a field's name or an automation rule must be mirrored in the page that states it. The pages most tied to the build:

| If this changes | Update |
|---|---|
| Cadence options or the cycle label formula | `sprint-planning/set-up-an-objective.md`, `sprint-planning/plan-a-cycle.md`, `start-here/words-we-use.md` |
| Start sprint or Complete sprint behaviour | `sprint-planning/start-a-sprint.md`, `sprint-planning/complete-a-sprint.md` |
| Capacity model | `sprint-planning/set-capacity.md` |
| How a task gets its cycle | `tasks/add-a-task.md` |
| The My day page | `tasks/use-my-day.md` |
| Task rules (automated tasks) | `tasks/automated-tasks.md` |
| Any page added, renamed or moved; the move to the live base | `start-here/quick-links.md`, `start-here/the-interfaces.md` |
