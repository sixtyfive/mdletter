# How?

```sh
wget https://github.com/sixtyfive/mdletter/archive/refs/heads/main.zip -O mdletter.zip
unzip mdletter.zip
mv mdletter-main mdletter
mkdir "Letter to Marge and Homer"
```

Now use your favorite text editor to create or edit one (or more) of the [Markdown](https://commonmark.org/help/) (`*.md`) files in the "Letter to Marge and Homer" directory, together with their templates and assets. Run the build from the parent directory, passing the document directory as the last argument:

```sh
rake -f mdletter/Rakefile all "Letter to Marge and Homer/"
```

To list available tasks, `rake -f mdletter/Rakefile -T`.

# Why?

Because life is too short to learn LaTeX properly and I'm still not willing to start using a WYSIWYG software for correspondence and other needs. Yes, there are similar projects, but I liked different ideas from different people, so here's mine. Also, I wanted a pipeline that uses Markdown together with HTML/CSS templates compiled to HTML using Pandoc and then compiled to PDF using Chromium's headless mode.

# Troubleshooting

Make sure the name of each `.md` file matches with a template in the document folder's `templates` directory or, failing that, in mdletter's own: either a folder `templates/<name>/` containing `layout.html` (and optionally `screen.css`, `mobile.css` and `print.css`) or a file pair `templates/<name>.template.html` and `templates/<name>.css`. If you want to create a different document type, you'll have to add a new template for it. Set `hard_line_breaks: true` in a file's YAML front matter to keep the line breaks of its text.

`{DATE}` anywhere in a file becomes the date of compilation, written in the file's language (`-de`/`-en` in its name, else `lang` in its front matter, else German). Other placeholders such as `{STREET}` are printed as they are and listed as a reminder. A `photo` or `signature` that isn't in the document folder is taken from mdletter's `res` folder.

If you get an error such as `unexpected "("`, make sure your `Pandoc` version is sufficiently up-to-date. At the time of this writing, 3.6.1 has just been released.

Problems with converting HTML to PDF via Chromium (or Chrome) are unfortunately often down to them having changed their command line options. Please don't hesitate to file an Issue so I can look into it.

# Prerequisites

- [rake](https://ruby.github.io/rake/)
- [Pandoc](https://pandoc.org/) for converting the Markdown to HTML
- [Chromium](https://www.chromium.org/getting-involved/download-chromium/) or Google Chrome, only if you wish to convert the HTML into a PDF as well

# Similar Projects

- https://github.com/jamct/panTexter (also see https://www.heise.de/select/ct/2018/7/1522040433200990)
- https://github.com/elipapa/markdown-cv
- https://github.com/mac-and-i/Normbrief-mit-Markdown
- https://github.com/mszep/pandoc_resume
- https://github.com/aaronwolen/pandoc-letter
