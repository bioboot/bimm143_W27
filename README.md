# Introduction to Bioinformatics (BIMM 143)

Website repo for UC San Diego's BIMM 143 undergraduate bioinformatics lab course for biology majors. This course is designed, authored and taught by [Barry J. Grant](https://thegrantlab.org).

Note that each quarter has its own repo and site, named `bimm143_<quarter>` (e.g. `bimm143_W27` → https://bioboot.github.io/bimm143_W27/). Older quarters are left in place as archives and permanent resources for that quarters students.

> **Side note:** If you are setting up a new course website and don't want all the bloat from this course, see the streamlined https://github.com/bioboot/course_theme repo for a clean Jekyll course theme.


## How the site is built

This is a [Jekyll](https://jekyllrb.com/docs/) static site (Hydejack theme) served by **GitHub Pages directly from the `gh-pages` branch** (Settings → Pages → *Deploy from a branch* → `gh-pages` / root). There is no GitHub Actions workflow: pushing to `gh-pages` publishes the site.

All content lives on the **`gh-pages`** branch. Work on that branch and push back to it.


## Previewing locally

The `Gemfile` uses the `github-pages` gem, so your local build uses the same Jekyll version (3.10) and plugins as GitHub. What you see locally should match the live site.

One-time setup (Ruby via Homebrew; see the [Jekyll macOS guide](https://jekyllrb.com/docs/installation/macos/)):

    gem install bundler
    bundle install

Then, from the repo folder:

    bundle exec jekyll serve

and open http://localhost:4000/.

**N.B.** Locally the site is served at the root (`localhost:4000/`), not at `/bimm143_W27/`, because `baseurl` is only filled in on GitHub (see below). All links built with `site.baseurl` or `relative_url` still work. To preview at the real path use:

    bundle exec jekyll serve --baseurl /bimm143_W27

If `bundle exec` complains after a Ruby or gem update, run `bundle update`.


## Where things live

Most of the time you only need to touch these files:

| File | What it holds |
|---|---|
| `index.md` | Course homepage (overview, meeting times, key links) |
| `schedule.md` | Week-by-week table and the detailed class sections (lectures, labs, videos, homework) |
| `assignments.md` | Assignment and grading policy, deadline calendar links |
| `_data/authors.yml` | **All per-quarter values** (see next section) plus the sidebar "about" text and social icons |
| `class-material/` | Lecture slides, lab handouts, syllabus PDF, data files |

Everything else (`_layouts/`, `_includes/`, `_sass/`, `_config.yml`) normally stays as is from quarter to quarter.


## Per-quarter values: edit these and nothing else

All values that change each quarter are kept in `_data/authors.yml`:

- **`corelinks:`** block
  - `quarter:` the quarter code, e.g. `W27`. Codes are `F`, `W` or `S` + two-digit year.
  - `syllabus:` path to the syllabus PDF in `class-material/`
  - `questionnaire:` pre-course questionnaire form
  - `officehours:` / `officetime:` student hours link and text
- **`barry:` → `social:`** the Piazza and GradeScope URLs. These are reused by `corelinks` via the YAML anchors `&piazza` / `*piazza`, so set each URL only once.
- **`barry:` → `about:`** the Instructional Assistants list and the full syllabus URL in the sidebar. This is Markdown, so it has to be edited by hand.

Worked out automatically, so **don't edit these**:

- **`baseurl`** is not set in `_config.yml`. GitHub Pages fills it in from the repo name, so `bimm143_W27` gives `/bimm143_W27`.
- **Term name** ("Winter 2027") comes from `corelinks.quarter` via `_includes/term-name.html`. Use `{% include term-name.html %}` anywhere in page text.
- **Homepage title**: the `[term]` placeholder in `index.md`'s front matter is replaced by the term name in `_layouts/about.html`.
- **Sidebar image** (`image:` in `_config.yml`) and **course logo** (`picture.src` in `authors.yml`) are stored without the quarter, and the templates add the baseurl.


## Liquid gotchas (learned the hard way)

- **Liquid does not run in `_config.yml`, `_data/*.yml` or page front matter.** `{{ site.quarter }}` there stays as literal text. Keep plain values in those files and do the combining in pages, layouts or includes.
- **Never put a `}` inside a `{{ … }}` tag, even in a quoted string.** Liquid ends the tag at the first `}`. That's why the title placeholder is `[term]`, not `{term}`.
- **Write site-internal links with the baseurl:** `{{ site.baseurl }}/schedule/` in Markdown, or `{{ '/path' | relative_url }}` in templates. Never type `/bimm143_W27/...` or a link into another quarter's site.
- **Keep `README.md` in the `exclude:` list in `_config.yml`.** Otherwise Jekyll would publish this file and run the Liquid examples in it.
- **Use `| relative_url` on a path only once.** Under Jekyll 4, `{% link %}` already includes the baseurl, so adding `relative_url` as well would double it. That's harmless today on Jekyll 3.10, but it matters if this ever moves to Jekyll 4.


## Day-to-day editing (collaborators)

    ## One-time clone
    git clone https://github.com/bioboot/bimm143_W27.git
    cd bimm143_W27

    ## Get the latest changes before editing
    git pull origin gh-pages

    ## Edit, then check locally
    bundle exec jekyll serve

    ## Stage, commit and push (this publishes the site)
    git status
    git add schedule.md
    git commit -m "Your message about the changes"
    git push origin gh-pages


## Rolling forward to a new quarter

The example below goes from W27 to S27. Substitute your own codes.

### 1. Copy last quarter's site with fresh history

Starting with fresh git history stops each new repo from carrying every past quarter's history (the old repos keep their own).

    cd ~/Dropbox/Teaching/UCSD
    mkdir -p BIMM143_S27/website && cd BIMM143_S27/website
    git clone --depth 1 https://github.com/bioboot/bimm143_W27.git bimm143_S27
    cd bimm143_S27
    ## If you want to start a fresh git history
    #rm -rf .git
    #git init -b gh-pages

### 2. Update the per-quarter values

In `_data/authors.yml`:

- [ ] `corelinks.quarter` → `S27`
- [ ] `corelinks.syllabus` → new syllabus filename
- [ ] `social.piazza` and `social.gradescope` → new course URLs
- [ ] `about:` → Instructional Assistants and the syllabus URL
- [ ] `corelinks.questionnaire`, `officehours`, `officetime`

In the page content:

- [ ] `index.md` and `schedule.md`: meeting days, times, rooms and number of sections
- [ ] `schedule.md`: lecture dates and any topic changes (see *Dates* below)
- [ ] `assignments.md`: deadline calendar links
- [ ] Syllabus: export the new PDF to `class-material/` and **delete last quarter's syllabus PDF**
- [ ] `class-material/Find_A_Gene_Project.pdf`: update due dates

Then check locally with `bundle exec jekyll serve`, and commit:

    git add -A
    git commit -m "Roll forward to S27"

### 3. Create the GitHub repo and turn on Pages

With the [GitHub CLI](https://cli.github.com/):

    gh repo create bioboot/bimm143_S27 --public --source . --push
    gh api -X POST repos/bioboot/bimm143_S27/pages -f "source[branch]=gh-pages" -f "source[path]=/"

Or in the browser: make a new empty repo named `bimm143_S27` (no README) and push to it:

    git remote add origin https://github.com/bioboot/bimm143_S27.git
    git push -u origin gh-pages

then in the repo go to Settings → Pages → *Deploy from a branch* → `gh-pages` / root.

### 4. Check the live site

After a minute or two, visit https://bioboot.github.io/bimm143_S27/ and check:

- [ ] Homepage title shows the new term
- [ ] Sidebar image, logo and social icons appear
- [ ] Syllabus, Piazza and GradeScope links go to the new quarter
- [ ] No dead links: run a link checker (e.g. https://www.deadlinkchecker.com/website-dead-link-checker.asp)


## Outside this repo (each quarter)

- [ ] **GradeScope:** previous course → Course Settings → *Duplicate Course*
- [ ] **Piazza:** create the new class
- [ ] **Google Forms** (pre-course questionnaire, post-course evaluation): make new ones, or reset the old ones via Responses → ⋮ → *Unlink form*, then ⋮ → *Delete responses*
- [ ] **Assignment deadline Google Calendar:** create or update it for the new dates, and check them against GradeScope
- [ ] **AWS EC2** (m5.2xlarge) instance request through CINFO: https://cinfo.ucsd.edu/default.aspx
- [ ] **BGGN-213** has its own repo (`bggn213_<quarter>`) and is rolled forward separately


## Dates

Lecture dates are generated by the RStudio project in `~/Dropbox/Teaching/UCSD/dates4classes/setup_dates/`. Set the first and second day of class in `setup_dates.Rmd`, then run `tmp_bimm.Rmd` to produce a Markdown table of dates to paste into `schedule.md`.
