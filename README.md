# How?

```sh
wget https://github.com/sixtyfive/mdletter/archive/refs/heads/main.zip -O mdletter.zip
unzip mdletter.zip
mv mdletter-main mdletter
mkdir "Letter to Marge and Homer"
```

Now use your favorite text editor to create or edit one (or more) of the [Markdown](https://commonmark.org/help/) (`*.md`) files in the "Letter to Marge and Homer" directory, together with any templates and images only this document needs (see [Setup](#setup) for shared ones). Run the build from the parent directory, passing the document directory as the last argument:

```sh
rake -f mdletter/Rakefile all "Letter to Marge and Homer/"
```

Placeholders beyond the top-level ones (`{DATE}`, `{STREET}` and so on), can be put underneath `placeholders:`.
They can also be set in `res/placeholders.yml` for all letters, or in the front matter of a specific letter. The latter takes precedence.

```yaml
placeholders:
  STARTING_DATE: 2027-02-01
  SALARY_EXPECTATION: 45000
```

Dates are printed in the letter's language.
To allow mdletter to be used for job application letters, as well, it understands some features of those.
The salary is printed as "45.000€ brutto im Jahr" or "$45,000 gross per year", depending.

To join the letter and its attachments into a single `collation.pdf`:

```sh
rake -f mdletter/Rakefile collate "Letter to Marge and Homer/"
```

This takes `letter.pdf`, then the PDFs listed under `attachments` in the front matter of `letter.md`, in that order:

```yaml
attachments:
- Lebenslauf
- Abschlusszeugnis Hogwarts
```

- The strings `Lebenslauf`, `CV`, `Resume` or `Curriculum Vitae` is the CV and expected in the document folder as `cv-xx.pdf`, preferably in the letter's language.
- Any other entry is turned into a file name: lower case, no articles and the like, `ä` as `ae` and so on, dashes for spaces.
  The second entry above becomes `abschlusszeugnis-hogwarts.pdf`, looked for in the document folder, its `attachments` folder and `res/attachments`.
- If there is no such file, but exactly one that starts with the same word, that one is taken and reported.
- If an entry has no PDF, nothing is joined, an older `collation.pdf` is removed and the missing ones are listed.
- It also writes `attachments.pdf` with just the attachments, without the letter and the CV, unless there are none besides the CV.

To list available tasks, `rake -f mdletter/Rakefile -T`.

# Setup

mdletter expects a `res` folder next to it with everything your documents share. It isn't part of this repository, so you have to create it yourself:

```
mdletter/
  Rakefile
  templates/              # used unless the document has its own
res/
  signature.png           # images named by `signature:` or `photo:` in the front matter
  portrait.jpg
  fonts/                  # see below
  attachments/            # PDFs that letters can list (subfolders are ignored)
Letter to Marge and Homer/
  letter.md
  cv-en.md
  templates/              # optional, wins over mdletter's
```

The document directory can be anywhere; only `mdletter` and `res` have to be next to each other. An image in the document directory wins over one of the same name in `res`.

## Fonts

| Template | Font | Files in `res/fonts/` |
|---|---|---|
| `letter`, `cv-de`, `cv-en` | [Jost](https://indestructibletype.com/Jost.html) in Light, Medium and Bold, with italics | `Jost-300-Light.otf`, `Jost-300-LightItalic.otf`, `Jost-500-Medium.otf`, `Jost-500-MediumItalic.otf`, `Jost-700-Bold.otf`, `Jost-700-BoldItalic.otf` |
| `englishCV_twocolumns` | Avenir LT Std Book | `AvenirLTStd-Book.woff` |
| `DINbrief` | the system's default sans-serif font | none |

`templates/font-faces.css` also declares the other weights of `Jost*`, in case you want to use them. If a font file is missing, there is no error: the browser silently uses its default font.

`englishCV_twocolumns` and `DINbrief` are stylesheets only. To use them, add a `layout.html` to their folder.

# Why?

Because life is too short to learn LaTeX properly and I'm still not willing to start using a WYSIWYG software for correspondence and other needs. Yes, there are similar projects, but I liked different ideas from different people, so here's mine. Also, I wanted a pipeline that uses Markdown together with HTML/CSS templates compiled to HTML using Pandoc and then compiled to PDF using Chromium's headless mode.

# Troubleshooting

Make sure the name of each `.md` file matches with a template in the document folder's `templates` directory or, failing that, in mdletter's own: either a folder `templates/<name>/` containing `layout.html` (and optionally `screen.css`, `mobile.css` and `print.css`) or a file pair `templates/<name>.template.html` and `templates/<name>.css`. If you want to create a different document type, you'll have to add a new template for it. Set `hard_line_breaks: true` in a file's YAML front matter to keep the line breaks of its text.

If you get an error such as `unexpected "("`, make sure your `Pandoc` version is sufficiently up-to-date. At the time of this writing, 3.6.1 has just been released.

Problems with converting HTML to PDF via Chromium (or Chrome) are unfortunately often down to them having changed their command line options. Please don't hesitate to file an Issue so I can look into it.

# Prerequisites

- [rake](https://ruby.github.io/rake/)
- [Pandoc](https://pandoc.org/) for converting the Markdown to HTML
- [Chromium](https://www.chromium.org/getting-involved/download-chromium/) or Google Chrome, only if you wish to convert the HTML into a PDF as well
- [poppler](https://poppler.freedesktop.org/) (`pdfunite`), only if you wish to join PDFs

# Similar Projects

- https://github.com/jamct/panTexter (also see https://www.heise.de/select/ct/2018/7/1522040433200990)
- https://github.com/elipapa/markdown-cv
- https://github.com/mac-and-i/Normbrief-mit-Markdown
- https://github.com/mszep/pandoc_resume
- https://github.com/aaronwolen/pandoc-letter
