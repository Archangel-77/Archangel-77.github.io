# CV package

The CV is published from this repository with GitHub Pages at:

**https://archangel-77.github.io/cv/**

| File | For | Why it exists |
|---|---|---|
| `index.html` | Humans | One self-contained file, no build step, no external assets. Prints to a designed A4 PDF. |
| `cv.txt` | Automated parsers | Plain ASCII for ATS ingestion and LLM-based screening, with no layout to mangle. |
| `og.png` | Link previews | 1200×630 Open Graph / Twitter card referenced by `og:image` and `twitter:image`. |

The ATS-safe DOCX/PDF generated from `generate_resume.py` is a local application-portal artefact and is not committed here.

## Why the HTML embeds structured data

`index.html` carries a JSON-LD `Person` schema in its `<head>`. Most screening
pipelines now parse a CV with a language model before a human sees it, and a
plain PDF gives that model nothing but positional text. The schema states name,
title, contact, location, spoken languages and `knowsAbout` explicitly, so the
machine reads the same facts a person does.

Verify it with Google's Rich Results Test, or:

```bash
curl -s https://archangel-77.github.io/cv/ | grep -A2 'application/ld+json'
```

## Print to PDF

Open `cv/index.html` in a browser and use the **Print / Save as PDF** button, or:

- **Chrome / Edge** — Ctrl+P, destination *Save as PDF*, paper **A4**,
  margins **Default**, and tick **Background graphics** off.
- **Firefox** — Ctrl+P, then *Print to File*.

The stylesheet sets `@page { size: A4 }` and keeps entries from splitting across
pages, so the output is stable. It is designed to land on two pages.

## Publish to GitHub Pages

This repository (`Archangel-77/Archangel-77.github.io`) is the GitHub Pages **user site**
for the account, so it is served at the domain root, and the CV sits at:

**https://archangel-77.github.io/cv/**

Pages is enabled for this repository (legacy build from branch `main`, folder `/`).
`index.html` is static HTML, so Jekyll ships it unchanged.

The old URL (`https://archangel-77.github.io/Archangel-77/cv/`) is kept alive by a redirect
page in the profile repository
([Archangel-77/Archangel-77](https://github.com/Archangel-77/Archangel-77/blob/main/cv/index.html)).

## Keeping it current

The CV files here and the profile README in the profile repository describe the same facts
and will drift. When something changes — a release, a new project, a finished contract —
update them in the same sitting. The numbers on this CV are deliberately limited to ones a
reader can verify:

- `feedstream-wnoj.onrender.com/healthz` returns 200 (the free instance may need a minute to wake)
- `conductor-task-queue` is on PyPI at the stated version
- the release count is visible on the Hutsix releases page
- the ADR count is visible in `feedstream/docs/adr/`

Do not add a metric that cannot be traced to a public artefact. A recruiter
cannot disprove an invented percentage, but an engineer across the table can,
and that is the only conversation that matters.
